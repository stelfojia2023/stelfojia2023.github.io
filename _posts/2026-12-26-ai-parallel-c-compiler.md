---
layout: post
title: 十六个代理并行，先把题拆成可锁任务
date: 2026-12-26 08:00:00 +0800
category: ai
tags:
  - AI 工程图解
---

Anthropic 写：单会话代理会停下来等人；要做整座大工程，就把多个 Claude 放进共享仓库的循环里，用测试、进度文件和任务锁，让它们在没有人盯的时候仍能往前走。

<!-- more -->

<nav class="toc" aria-label="目录">
  <ol>
    <li><a href="#why">问题与为什么值得读</a></li>
    <li><a href="#reading">按原文顺序拆解</a></li>
    <li><a href="#figure">图解</a></li>
    <li><a href="#practice">对工程实践的意义</a></li>
  </ol>
</nav>

## 问题与为什么值得读
{: #why}

文章标题是 *Building a C compiler with a team of parallel Claudes*。作者署名为 Nicholas Carlini（Anthropic Safeguards 团队研究员）；页上机构作者写作 Anthropic。发布日期是 2026 年 2 月 5 日。官方页是 <https://www.anthropic.com/engineering/building-c-compiler>；研究路径会跳到同一篇。本篇不转载页内完整脚本与演示视频。

全文要解决的问题是：现成的代理脚手架（scaffold）多半要人一直在线；长任务做到一半就会停下来等下一句。作者要说明：用「agent teams」——多个 Claude 实例在共享代码库上并行、不靠人实时插手——怎样把可做的事放大；并以「从零写一个能编 Linux 内核的 Rust 版 C 编译器」做压力测试，写出套具（harness）、测试、并行与上限。

这篇值得读，是因为它没有停在「跑了很多次 Claude」的宣布。它按顺序写清：无限循环怎样逼代理持续接任务、任务锁怎样避免抢同一题、测试与进度文件怎样替人指路、大一统任务（编 Linux 内核）怎样用 GCC 作在线对照才拆得开，以及编译器实际做到哪里、仍缺什么。页上的数字与限制是作者给出的实验记录，本篇只转述，不复测。

用户没有提供全文。下面按我打开的这一页，依原文顺序做详细转述。短句里的专名保留原文写法。不是逐段完整翻译。

我把这篇和本栏已读几篇放在一起时的读法，先标在这里：2026 年 11 月 30 日写过长跑代理的套具；12 月 4 日写过多代理检索；12 月 20 日写过长应用的规划与评测拆分；12 月 25 日写过技能文件夹。这一页谈的是多实例并行写同一座大工程时，环境与验证器怎样替代「人坐在旁边」。这是我的对照，不是他们这篇的主张。

## 按原文顺序拆解
{: #reading}

### 为什么要 agent teams

作者开篇写：他在试验一种监督语言模型的方式，叫做 agent teams。多个 Claude 实例在共享代码库上并行工作，不靠人实时插手；这会明显扩大 LLM 代理能做的事的范围。

压力测试是：让 16 个代理从零写一个基于 Rust 的 C 编译器，目标是能编译 Linux 内核。作者写：将近 2000 次 Claude Code 会话、约 2 万美元 API 费用之后，代理队交出约 10 万行编译器，能在 x86、ARM、RISC-V 上构建 Linux 6.9。

作者收束这一节：编译器本身有意思，但重点是长跑、自主的代理队套具——怎样写测试让代理在没人盯时仍不跑偏、怎样拆工作让多个代理并行推进，以及这套做法撞到哪里就上不去。

### 长跑循环；再并行

作者写：现成脚手架（如 Claude Code）要求操作者在线一起干。长而难的题，模型往往做一部分就停下来，等下一句、状态更新或澄清。

为了引出持续、自主的进度，作者做了一个把 Claude 放进简单循环的套具（文中提到若见过 Ralph-loop 会眼熟）：做完一件立刻接下一件。作者强调：要在容器里跑，不要在你的真机上跑。循环用短脚本示意：取当前短 commit、写日志、用 `--dangerously-skip-permissions` 和非交互 `-p` 喂 `AGENT_PROMPT.md`，再无限重复。

提示里作者告诉 Claude：问题是什么；把题拆小；跟踪正在做什么、下一步做什么；并有效地一直做到「完美」。作者补了一句：在「完美」这一点上 Claude 没得选——循环会永远跑；他也写过一次 Claude 误用 `pkill -9 bash` 把自己和循环一起杀掉。

并行要解决单代理套具的两点弱处：一次只能干一件；范围变大时，并行调试更有效；多代理还允许分工——有人解题，有人维护文档、盯代码质量、做专门子任务。

实现很素：新建一个裸 git 仓库；每个代理一个 Docker 容器，上游挂到 `/upstream`；容器里克隆到 `/workspace`；做完再推回上游。防抢题的同步算法是：

1. Claude 用往 `current_tasks/` 写文本文件的方式「锁」住任务；两个代理抢同一锁时，git 同步会逼第二个换题；
2. 做完后 pull、合并别人的改动、push，再去掉锁；冲突很常见，作者写 Claude 通常能处理；
3. 外层无限循环再开新会话、新容器，重复。

作者标明：这是很早的研究原型。还没有别的代理间通信，也没有强制的高层目标管理流程，也没有编排代理。多数时候 Claude 自己挑「下一个最明显」的问题；卡住时往往会维护失败路径和剩余任务文档。

### 测试、站在 Claude 一边、并行与角色

作者写：循环有用，前提是 Claude 能判断怎样算进步。他大部分力气花在环境——测试、反馈、进度文件——让代理在没人时也能定向。

- **极高质量测试。** 代理会自主去解你给的题；验证器差一点，它就解错题。作者写：要找高质量编译器测试套件、给开源包写验证与构建脚本，并盯 Claude 常犯的错，再补新测试。项目后期 Claude 常在加新功能时弄坏旧功能；于是加了持续集成与更严的约束，让新提交不能破坏已通过的代码。
- **站在 Claude 一边写套具。** 每个代理掉进无上下文的新容器，会先花时间定向；因此要维护详尽 README 与进度文件。还要绕开模型局限：上下文窗口污染——测试不要打印成千上万无用字节，重要信息写进日志，错误行带 `ERROR` 方便 grep，并预计算汇总统计；时间盲——Claude 不知道时间，会乐意跑几个小时测试，所以进度要少打、并提供 `--fast` 抽 1% 或 10% 样本；样本对单代理确定、跨虚拟机随机，以便仍能覆盖又各自看出回归。
- **让并行容易。** 许多独立失败测试时，各锁一题即可。测试通过率到约 99% 后，各代理去让不同小开源项目（如 SQLite、Redis、libjpeg、MQuickJS、Lua）编过。编 Linux 内核时却卡死：那是一整块大任务，大家都撞同一 bug、修同一处、互相覆盖。修复办法是用 GCC 当在线已知良编译器：随机用 GCC 编大部分内核文件，只用 Claude 的编译器编剩余文件；能启动则问题不在 Claude 那一子集，否则再收窄。这样各代理可并行修不同文件。之后还要用 delta debugging 找「合在一起失败、分开成功」的文件对。
- **多种角色。** 一人合并重复实现，一人提编译器自身性能，一人管生成代码效率，一人从 Rust 开发者视角改结构，一人写文档。

### 能力边界与限制

作者写：这是能力基准，用来压测今天勉强能做到的上限。同一编译器项目贯穿 Claude 4 系列：Opus 4 早期几乎做不出能用的编译器；Opus 4.5 才跨过能通过大测试套件的门槛，但仍编不动真大项目；Opus 4.6 再测极限。

评估数字（作者给出，本篇不复测）：近 2000 次会话、约两周；约 20 亿输入 token、1.4 亿输出 token；费用略低于 2 万美元。洁净室实现（开发中无外网），只依赖 Rust 标准库。约 10 万行，能构建可启动的 Linux 6.9（x86 / ARM / RISC-V），也能编 QEMU、FFmpeg、SQLite、postgres、redis；多数编译器测试套件（含 GCC torture）通过率约 99%；还能编并跑 Doom。

限制也写在页上：缺启动 Linux 所需的 16 位 x86 编译器，这一段调用 GCC；自有汇编器与链接器仍 buggy，演示视频用了 GCC 的；尚未成为可即插即用的真编译器替代品；生成代码效率差，全开优化仍不如 GCC 关优化；Rust 代码质量合理，但远不到专家水平。Opus 做不出满足 Linux 32k 限制的 16 位实模式代码生成（用 66/67 前缀时输出超过 60kb），于是在 x86 这一段「作弊」调 GCC；ARM 与 RISC-V 可完全自编。

展望处作者写：agent teams 显示整座复杂项目有可能自主落地，用户可以把目标订得更大；但全自主开发有真风险——人坐旁边能当场挡质量问题，只看测试绿容易误以为做完。作者做过渗透测试，对「部署从未亲自核过的软件」感到不安。他预期正面用途会多于负面，但需要新策略。

## 图解
{: #figure}

<figure class="diagram">
  <svg viewBox="0 0 720 440" width="100%" height="auto" role="img" aria-label="并行代理队：循环、任务锁与验证器">
    <rect x="40" y="24" width="200" height="120" rx="8" fill="none" stroke="currentColor"/>
    <text x="56" y="52" font-size="15" font-family="sans-serif">外层循环</text>
    <text x="56" y="80" font-size="13" font-family="sans-serif">新容器 + 新会话</text>
    <text x="56" y="106" font-size="13" font-family="sans-serif">做完立刻接下一件</text>
    <rect x="260" y="24" width="200" height="120" rx="8" fill="none" stroke="currentColor"/>
    <text x="276" y="52" font-size="15" font-family="sans-serif">任务锁</text>
    <text x="276" y="80" font-size="13" font-family="sans-serif">current_tasks/*.txt</text>
    <text x="276" y="106" font-size="13" font-family="sans-serif">抢同一题就换题</text>
    <rect x="480" y="24" width="200" height="120" rx="8" fill="none" stroke="currentColor"/>
    <text x="496" y="52" font-size="15" font-family="sans-serif">共享上游</text>
    <text x="496" y="80" font-size="13" font-family="sans-serif">pull / merge / push</text>
    <text x="496" y="106" font-size="13" font-family="sans-serif">冲突常见但可解</text>
    <rect x="120" y="180" width="480" height="100" rx="8" fill="none" stroke="currentColor"/>
    <text x="136" y="214" font-size="15" font-family="sans-serif">验证器与进度文件（替人指路）</text>
    <text x="136" y="242" font-size="13" font-family="sans-serif">短日志、ERROR 同行、汇总统计、README / 进度</text>
    <text x="136" y="268" font-size="13" font-family="sans-serif">大一统任务用 GCC 对照拆开，再并行修文件</text>
    <rect x="120" y="310" width="480" height="100" rx="8" fill="none" stroke="currentColor"/>
    <text x="136" y="344" font-size="15" font-family="sans-serif">仍要守住的上限</text>
    <text x="136" y="372" font-size="13" font-family="sans-serif">测试绿 ≠ 已人工核验可部署</text>
    <text x="136" y="398" font-size="13" font-family="sans-serif">16 位 x86 等缺口仍可能调外部编译器</text>
  </svg>
  <figcaption>原创示意图。只根据上文「循环、任务锁、验证器、大任务拆分与上限」来画，不是 Anthropic 原文里的插图。</figcaption>
</figure>

## 对工程实践的意义
{: #practice}

这篇对工程实践的具体意义，在于把「多开几个代理」改成「先把题拆成可锁、可验证、可合并的单元，再让循环不停接」。没有近乎正确的验证器，并行只会更快解错题；没有进度文件与短日志，新容器里的代理会把上下文浪费在定向和刷屏上；把一整块不可拆的任务丢给十六个实例，它们会撞同一堵墙并互相覆盖。

适合时的 Agent / 设备例子（标明：这是我的类比，不是原文案例）。做 ESP32 上的 OCPP 充电桩固件回归时，不必让十六个代理同时改同一份协议状态机。更贴近这篇的做法是：把失败用例拆成可锁任务（例如 `current_tasks/ocpp-boot-notification.txt`、`current_tasks/ocpp-meter-values.txt`）；每个容器只锁一题；测试输出只打几行并带 `ERROR`；大而整的「整桩联调」先用已知良参考实现对照，再收窄到个别模块。写入设备、远端动作前仍要标停点，例子默认只读或模拟。

保留页上的限制：这篇是一次昂贵的能力压测与套具笔记，不是宣称任意仓库套上同样循环就能交出可部署产品；作者自己写下的缺口（16 位 x86、汇编链接、代码效率、人工核验）不能略过。
