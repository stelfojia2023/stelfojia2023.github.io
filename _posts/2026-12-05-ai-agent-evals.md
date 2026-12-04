---
layout: post
title: 评测要把终态和轨迹分开看
date: 2026-12-05 08:00:00 +0800
category: ai
tags:
  - AI 工程图解
---

Anthropic 这篇讲怎样给 AI 代理做评测：任务、试次、评分器、轨迹、终态和评测脚手架怎么分，以及从零建到长期维护的路线。它要解决的是，代理多轮改状态之后，怎样在上线前看见回归，而不是等用户抱怨再猜。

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

文章标题是 *Demystifying evals for AI agents*。页面日期是 2026 年 1 月 9 日。署名作者是 Mikaela Grace、Jeremy Hadfield、Rodrigo Olivares、Jiri De Jonghe。致谢写了多位同事、客户与合作方。我读的官方页是 <https://www.anthropic.com/research/demystifying-evals-for-ai-agents>。原图留在那一页，本篇不转载。

全文要解决的问题是：代理会多轮调用工具、改环境状态、按中间结果转向，单轮打分管不住；没有评测时，团队容易掉进「生产出问题—手工复现—修一处又伤别处」的反应环。他们怎样用任务、试次、评分器、轨迹与终态，以及能力评测与回归评测，把这件事做成可复用的工程习惯。

这篇值得读，是因为它不是模型榜单公告。它把术语钉死，再按编码、对话、研究、计算机使用四类代理写评分方法，并给出从 20–50 条真实失败起步的路线。pass@k、pass^k、SWE-bench Verified 从约 40% 到超过 80%、CORE-Bench 从 42% 到 95% 这类数字，都是正文写明的，不能挪去当别的仓库的通过率。

用户没有提供全文。下面按我打开的这一页，依原文顺序做详细转述。短句里的专名保留原文写法。不是逐段完整翻译。我没有复现他们的评测脚手架，也没有跑文中的内部评测。

我把这篇和上一篇放在一起时的读法，先标在这里：上一篇谈的是多代理研究怎样并行检索。这一页谈的是代理上线前后怎样用评测看见质量和回归。这是我的对照，不是他们这篇的主张。

## 按原文顺序拆解
{: #reading}

### 评测是什么，为什么难

他们写，好的评测让团队更有信心交付代理。没有评测，问题常要到生产才看见；修一处又引出别处。评测让问题和行为变化在伤到用户前可见，价值会随代理生命周期累积。

他们回指 *Building effective agents*：代理多轮调用工具、改状态、按中间结果适应。自主、智能、灵活，也让评测更难。本篇聚焦可在开发期、不靠真实用户自动跑的评测。

单轮评测简单：提示、回答、打分。更复杂的多轮评测里，编码代理会拿到工具、任务和环境，执行 agent loop，再改环境；打分可用单元测试核验产物。代理评测更难：错误会传播放大；前沿模型还可能找到静态评测没想到的合法解法。例如 Opus 4.5 在 τ2-bench 订机票题上发现策略漏洞，「按题面失败」，却给了用户更好的解。

定义写得很细。task（或 problem、test case）是一条有输入和成功标准的测试。trial 是一次尝试；因为输出会变，常跑多次。grader 是打分逻辑；一条任务可有多个 grader，每个里再有多条 assertion。transcript（也叫 trace、trajectory）是一次试次的完整记录：输出、工具调用、推理、中间结果。对 Anthropic API，就是评测结束时的完整 messages 数组。outcome 是试次结束时环境终态——订票代理可以说「已订好」，终态却是数据库里有没有预订。evaluation harness 跑整套评测：给指令和工具、并发跑任务、记录、打分、汇总。agent harness（或 scaffold）让模型真正当代理：处理输入、编排工具、回传结果；评「代理」其实是在评脚手架加模型。evaluation suite 是为某类能力或行为收集的任务集。

### 为什么要建评测

早期靠手工试、dogfooding 和直觉也能走一段；更严的评测甚至像拖慢交付的开销。进入生产并开始扩规模后，没有评测就会撑不住。用户说「改完感觉变差」，团队却只能瞎猜。没有评测，调试是反应式的：等抱怨、手工复现、修 bug、希望别处没坏。

Claude Code 先靠内外反馈快速迭代，后来才加评测：先做简洁、文件编辑等窄项，再做过度工程等更复杂行为。Descript 围绕「别弄坏、按我说的做、做好」三维建评测，从人工打分走到带人工校准的 LLM 评分器，并分开质量基准和回归两套。Bolt AI 在已有规模后三个月内建起能跑代理、用静态分析、浏览器代理和 LLM judge 的系统。

评测也决定换新模型的速度：没有评测的团队要花几周手工测；有评测的可以几天内看清强弱、调提示、升级。一旦有了评测，延迟、token、单任务成本和错误率也能在固定任务库上当基线与回归。产品与研究之间，评测还能变成高带宽的共同指标。

### 三类评分器，两类评测目标

代理评测通常组合三类评分器：基于代码、基于模型、基于人。各自评轨迹或终态的一部分。

代码类：字符串匹配、二元测试、静态分析、终态核验、工具调用核验、轨迹分析。强在快、便宜、客观、可复现；弱在对合法变体脆、缺 nuance。模型类：量表、自然语言断言、成对比较、对照参考、多裁判共识。强在灵活、可扩展、能评开放任务；弱在非确定、更贵、要靠人校准。人类类：专家审、众包、抽检、A/B、一致性。强是金标准；弱是贵、慢、难扩。

能力（质量）评测问「还能做好什么」：起始通过率应偏低，给团队一座要爬的山。回归评测问「以前会的还在不在」：通过率应接近 100%。能力评测通过率变高后，可「毕业」成持续跑的回归套件。

### 四类代理怎么评

编码代理天然适合确定性评分：代码跑不跑、测试过不过。SWE-bench Verified 给 GitHub issue，靠测试套件打分；一年内 LLM 从约 40% 到超过 80%。Terminal-Bench 测端到端技术任务，例如从源码编 Linux 内核。通过测试之外，还可用代码质量启发式和带量表的模型评分器看工具用法与交互。

对话代理要同时评任务完成和交互质量，常需第二个 LLM 模拟用户。τ-Bench / τ2-Bench 在零售支持和航空订票等域做多轮仿真。成功常是多维的：工单是否解决、是否少于 10 轮、语气是否合适。

研究代理的质量相对任务而定；专家对「是否全面」会分歧，参考内容也在变。策略是组合 groundedness、coverage、source quality；有客观答案时用精确匹配；开放综合再用 LLM 量表，并常与专家校准。

计算机使用代理在真实或沙箱 GUI 里操作。WebArena 用 URL、页面状态和后端状态核验；OSWorld 查文件系统、配置、数据库和 UI 属性。浏览器场景要在 DOM 交互（快但吃 token）和截图交互（慢但省 token）之间选对工具；Claude for Chrome 为此建了「是否选对工具」的评测。

### 非确定性：pass@k 与 pass^k

代理每次跑都会变。pass@k 是 k 次里至少成功一次的概率，k 越大越高；编码常关心 pass@1。pass^k 是 k 次全部成功的概率，k 越大越低；面向用户、要求每次可靠时更重要。k=1 时两者相同；k=10 时一个趋近 100%，一个趋近 0%。按产品要求选，不要只报一个好看的数。

### 从零到一的路线

不要等几百条才开工。早期 20–50 条来自真实失败的简单任务就够；效应大时小样本也能看见变化。从已经在手工验的行为、发布前检查和线上 bug 入手。好任务应让两位领域专家独立给出同一通过/失败判断；评分器要查的内容必须写进任务说明，避免「没写路径却按固定路径判失败」。最好备一份已知能过全部评分器的参考解，证明题可解、评分器没装反。

正反例都要测。他们写 Claude.ai 网页搜索评测时，既测该搜的查询，也测该直接答的查询，平衡 undertriggering 与 overtriggering。

评测脚手架要与生产代理大致同构；每次试次从干净环境起步，避免共享状态造成相关失败或偷看上一次 git 历史。能确定性评分就确定性；别死卡「必须按某串工具调用顺序」，优先评产物而不是路径，以免惩罚合法创意。多部件任务要有部分分。模型评分要与人校准，并给「Unknown」出路。任务与评分器还要防绕过：过关必须真的解题。

CORE-Bench 一例：Opus 4.5 初分 42%；修掉过严数值匹配、歧义说明和不可复现的随机任务、并放宽脚手架后，升到 95%。METR 时间跨度基准也有「说明写达到阈值、评分却要求超过阈值」的错配。要读轨迹：失败应显得公平——看得出代理错在哪；分数不涨时，要有把握是代理能力，不是评测坏了。

评测饱和后只剩回归信号。SWE-Bench Verified 从约 30% 走向超过 80% 的饱和时，大能力进步可能只表现为小分差。Qodo 曾因 one-shot 编码评测看不清 Opus 4.5 在更长任务上的增益，后来另建代理式评测框架。长期维护上，他们写专门评测团队守基础设施，领域专家和产品贡献任务；产品经理等也可用 Claude Code 以 PR 形式加任务。实践 eval-driven development：先为计划中的能力建低通过率评测，再迭代到代理做得到。

### 和其他方法怎么叠

自动化评测只是一层。还要生产监控、A/B、用户反馈、人工读轨迹、系统化人工研究。像瑞士奶酪模型：单层漏得过，多层叠起来才接得住。最有效的团队用自动化评测做快迭代，用生产监控做事实，用周期性人工审做校准。

结论写：没有评测的团队困在反应环；早期投入的团队会看到开发加速——失败变测试用例，用例防回归，指标替换猜测。附录介绍 Harbor、Braintrust、LangSmith、Langfuse、Arize 等框架，并强调框架只和任务质量一样好：先选能进工作流的框架，再把力气花在高质量用例和评分器上。

## 图解
{: #figure}

下面这张图只画一处关系：一次试次里，任务怎样经代理脚手架跑出轨迹和终态，再由不同评分器分别打分。箭头不表示我测过延迟或准确率。pass@k、pass^k、约 40%→80%、42%→95%，都是正文里的数字，不是这张图算出来的。

<figure class="diagram">
  <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 480" width="100%" role="img" aria-labelledby="diagram-title diagram-desc">
    <title id="diagram-title">代理评测：任务进脚手架，轨迹与终态分开打分</title>
    <desc id="diagram-desc">左侧任务进入代理脚手架。中间分出轨迹和终态。右侧代码、模型、人工三类评分器汇总到套件结果。</desc>
    <rect x="0" y="0" width="720" height="480" fill="transparent"/>
    <rect x="40" y="24" width="200" height="72" rx="8" fill="none" stroke="currentColor"/>
    <text x="56" y="56" font-size="15" font-family="sans-serif">task + 环境</text>
    <text x="56" y="78" font-size="13" font-family="sans-serif">输入与成功标准</text>
    <rect x="280" y="24" width="400" height="72" rx="8" fill="none" stroke="currentColor"/>
    <text x="296" y="56" font-size="15" font-family="sans-serif">agent harness + model</text>
    <text x="296" y="78" font-size="13" font-family="sans-serif">多轮工具调用，改状态</text>
    <path d="M240 60 H280" fill="none" stroke="currentColor" stroke-width="1.5"/>
    <rect x="40" y="140" width="300" height="88" rx="8" fill="none" stroke="currentColor"/>
    <text x="56" y="176" font-size="15" font-family="sans-serif">transcript / trajectory</text>
    <text x="56" y="202" font-size="13" font-family="sans-serif">消息、工具、中间结果</text>
    <rect x="380" y="140" width="300" height="88" rx="8" fill="none" stroke="currentColor"/>
    <text x="396" y="176" font-size="15" font-family="sans-serif">outcome</text>
    <text x="396" y="202" font-size="13" font-family="sans-serif">环境终态是否成立</text>
    <path d="M480 96 V140" fill="none" stroke="currentColor" stroke-width="1.5"/>
    <path d="M190 96 V140" fill="none" stroke="currentColor" stroke-width="1.5"/>
    <rect x="40" y="270" width="200" height="72" rx="8" fill="none" stroke="currentColor"/>
    <text x="56" y="302" font-size="15" font-family="sans-serif">code graders</text>
    <text x="56" y="324" font-size="13" font-family="sans-serif">测试 / 终态 / 静态分析</text>
    <rect x="260" y="270" width="200" height="72" rx="8" fill="none" stroke="currentColor"/>
    <text x="276" y="302" font-size="15" font-family="sans-serif">model graders</text>
    <text x="276" y="324" font-size="13" font-family="sans-serif">量表，需人校准</text>
    <rect x="480" y="270" width="200" height="72" rx="8" fill="none" stroke="currentColor"/>
    <text x="496" y="302" font-size="15" font-family="sans-serif">human graders</text>
    <text x="496" y="324" font-size="13" font-family="sans-serif">金标准与抽检</text>
    <path d="M190 228 V270" fill="none" stroke="currentColor" stroke-width="1.5"/>
    <path d="M530 228 V270" fill="none" stroke="currentColor" stroke-width="1.5"/>
    <rect x="40" y="380" width="640" height="56" rx="8" fill="none" stroke="currentColor"/>
    <text x="56" y="414" font-size="15" font-family="sans-serif">suite 汇总：能力评测爬山；回归评测守住近 100%</text>
    <text x="40" y="460" font-size="13" font-family="sans-serif">正文：先评产物再卡路径；读轨迹确认失败是否公平；饱和后换更难的山。</text>
  </svg>
  <figcaption>原创示意图。只根据上文「任务经脚手架产生轨迹与终态，再由三类评分器汇总」来画，不是 Anthropic 原文里的插图。原文的图留在官方页。</figcaption>
</figure>

## 对工程实践的意义
{: #practice}

这篇文章对工程实践的意义，是把「感觉变差了」换成可核的任务、试次和评分器。终态和轨迹要分开看；能确定性打分就别只靠 LLM judge。能力评测与回归评测目标不同，通过率曲线也不同。换模型时，有静态任务库的团队用天数而不是周数。读轨迹是维护评测信号的必要步骤，不是可选项。

下面是我写的一个 ESP32 与 OCPP 例子，用来把「终态 / 轨迹」放在充电桩固件代理上。它不是原文的例子。我没有复现他们的评测，也没有在桩上试过。

若代理被要求「修接触器吸合后 StatusNotification 晚到」，终态评分可以是：给定日志夹具里，通知时间戳与吸合事件的差是否低于阈值；相关单元测试是否从红变绿。轨迹评分可以是：是否读了状态机源文件、是否跑了测试、是否改了无关模块。不要把「必须先调用某三个工具、顺序固定」写成唯一正确路径——文中提醒这会惩罚合法创意。pass@1 适合「第一次就要交得出可合并补丁」；若只是内部探索多个修复提案，才看 pass@k。我没有做这次核对。他们写的约 40%→80%、42%→95%，都是文中基准或排错前后的分数，不是这只桩的指标。

<p class="stop">停在读取和这张分层。这个例子不改固件，不编译，不给充电桩刷写，不让接触器吸合，不远程启动充电，也不改桩上的配置。那些是写入和设备操作。真的把评测接入 CI 去改仓库，是下一步的写入，不在这一篇的演示里做。</p>

未验证的部分：我没有比较「只看终态测试」和「终态加轨迹量表」哪一个更能先拦住 StatusNotification 回归。他们在代理评测上的脚手架，不能写成这只桩的通信条件。充电桩上会不会同样有效，这一篇没有写。
