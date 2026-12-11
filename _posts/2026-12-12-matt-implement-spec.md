---
layout: post
title: 第17课：整份规格一次建造，用任务图并行
date: 2026-12-12 08:03:00 +0800
category: matt
tags:
  - Matt 技能课
---

implement-spec 读规格与带阻塞边的票，把整份规格落在一条集成分支上。编排代理按任务图的前沿并行派出实现子代理，合并后再做一次 code-review。这一课停在调用之前。

<!-- more -->

<nav class="toc" aria-label="目录">
  <ol>
    <li><a href="#original">英文原文</a></li>
    <li><a href="#explain">中文翻译与讲解</a></li>
    <li><a href="#example">示例</a></li>
  </ol>
</nav>

## 英文原文
{: #original}

这一课讲 Matt Pocock 的技能 `implement-spec`。官方说明页是 <https://www.aihero.dev/skills-implement-spec>。官方技能文件是 <https://github.com/mattpocock/skills/blob/main/skills/engineering/implement-spec/SKILL.md>。仓库说明是 <https://github.com/mattpocock/skills/blob/main/README.md>。本课是本站的第 17 课。上一课是 wizard。说明页把它写成 Engineering 栏里、wizard 之后的建造项：一次建造整份规格，并用并行子代理。本课只讲 `/implement-spec`。

未获准全文转载。每个来源只摘不超过 25 个英文词，其余用我的话说明。

说明页的短摘：

> Build a whole spec at once, with parallel subagents.

技能文件的短摘，不是和上一句连在一起的原文：

> The tickets are not a list of steps.

官方顺序我按 <https://www.aihero.dev/skills> 上印出的栏目核对，不按发布时间。这一页的 Engineering 栏，implement-spec 排在 wizard 之后，也是该栏目前印出的最后一项。Shaping 栏里尚未单讲的 prototype、research 仍排在 improve-codebase-architecture 之前。已核验的游标已经走到 implement-spec，本课不倒回去重排。总览和说明页不一致时，跟说明页上的用法，下一课的目录位置跟总览栏的顺序。下一课因此进入 Productivity 栏里尚未单讲的 `handoff`（`grill-me` 已在更早课次讲过），说明页在 <https://www.aihero.dev/skills-handoff>。

说明页写：`implement-spec` 接过一份规格和它的票，在一次运行里把整份东西落地。编排代理把每张票交给一个在自己 git worktree 里干活的实现子代理，把完成的分支并进同一条集成分支，再对结果跑 code-review，并按追踪器的方式把票关掉。它把票读成任务图，不是清单。阻塞边决定什么能开工；任何时刻都有一批阻塞都已落地的前沿票，前沿上的票同时跑。这和一张一张做票不同。图的形状定节奏，不是追踪器上的排列顺序。

说明页写，你输入 `/implement-spec` 才调用；代理不会自己伸手。适用：规格已拆成带阻塞边的票，你要一次跑完。一张一张、在自己上下文里清完再开下一张，用 implement。规格还没拆成票，先 to-tickets。没有真正图结构的小改动，直接 implement。

前提：要有 issue tracker，并且是 setup-matt-pocock-skills 配过的那一种；没配就停，让你先跑 setup，不猜测。票要有 to-tickets 写下的阻塞边；没有边，图是平的，所有票会一起开工。套具要能在后台跑子代理，并给每个子代理一个 git worktree；若子代理只能串行，它就只是更慢的 implement。

说明页写，一切落在一条集成分支上。每个实现者：开工前确认 worktree 基于集成分支；用 tdd 一片红绿地建票；汇报完成前先把集成分支尖端并进自己的分支，好让落地是快进。追踪器决定要不要开 PR。若追踪器靠 PR 关工，或你要求开，第一次合并后开草稿 PR；结束时重写 PR 正文，把 code-review 报告评上去，再标成 ready。否则运行停在集成分支上，票按追踪器本地关法关掉，本地 markdown 追踪器可以完全离线。

实现者与编排者主要通过上下文指针通信：规格、票、共享探索笔记、更早的提交；少贴摘要。这样每个子代理提示保持小，编排者窗口留给任务图。

技能文件写的过程分九步：读规格与票，看清任务图；可选地用探索子代理查代码或文档，笔记存到仓外、供以后子代理读；建集成分支，需要时在第一次合并后开草稿 PR；每张票一个新的实现子代理，各自 worktree 与分支，先对齐集成分支，再调用 tdd，完成前并入集成尖端；完成后由合并子代理并进集成分支；前沿变化就再派实现者；全部完成后对集成分支调用 code-review，问题交给一个新的实现子代理修；有草稿 PR 就重写正文、评论审查报告并标 ready，否则按追踪器关票并报告集成分支；清理 worktree。

说明页还写了几处边界。它替代的是「你自己当调度，一张票开一次会话」；代价是你不再逐张盯着落地过程，而是最后审集成分支。不需要 GitHub：本地 markdown 追踪器可以停在分支上。code-review 只能在全部票落地后跑一次；中途跑会把未建的票当成失败，触发修了又审的环。两个前沿票若碰同一共享文件，要加阻塞边，或在探索笔记里钉死名字。GitHub 上阻塞计数常要等 PR 合并才降，中途应让编排者按已并进集成分支的票自己算前沿。它不替代 Sandcastle 或 AFK 脚本；真要无人值守，确定性回路更快更稳。worktree 里读不到 gitignore 的夹具时，关键票应改在主检出里跑。

## 中文翻译与讲解
{: #explain}

先译短摘。说明页那句的意思是：一次建造整份规格，并用并行的子代理。技能文件那句的意思是：票不是步骤清单。我的理解：调度单位是任务图的前沿，不是追踪器上从上到下的编号。

作者的说法是：这一项站在「规格与票已经齐、要一次落完整份」的线上。编排代理管图与合并；实现子代理在 worktree 里用 tdd 建票；审查只在全部落地后做一次。我的理解：把它当成「把多张可并行的票交给一个编排会话」，不要当成「让代理在没有阻塞边时把所有票同时砸进同一文件」。

不用它，会卡在这里：固件仓已经有一份只读 OCPP 报文夹具客户端的规格，to-tickets 拆出带阻塞边的五张票，可是你还在一张一张新开会话、自己记哪张解阻。上一课 wizard 只写人必须点的设置脚本。这一课连脚本都不进。它先问：规格路径或编号是什么，票图的前沿能不能并行，你点头调用之后才开集成分支。

按说明页和技能文件合在一起的用法，做这六步。这六步是人怎样开车：

1. 确认下一步要的是「整份规格一次落地」，不是单票 implement，也不是还没拆票的 to-tickets。
2. 确认追踪器已由 setup-matt-pocock-skills 配好，票上有阻塞边，套具能后台跑子代理并给 worktree。
3. 输入 `/implement-spec`，并给出规格的指针：议题号或文件路径。先让它读规格与票，画出任务图与当前前沿。
4. 看它是否先建集成分支，再按前沿并行派实现子代理；每个实现者是否调用 tdd，完成前是否并入集成尖端。
5. 全部票进集成分支之后，才允许它跑一次 code-review；修问题用一个新的实现子代理，不要中途再开一轮宽审查。
6. 本课示例不停在真的调用，也不进入真的建分支、开 PR、改固件。

术语。implement-spec，整份规格实现：一次运行里把规格与全部票落到一条集成分支。task graph，任务图：票加上阻塞边。frontier，前沿：阻塞都已落地、可以立刻开工的那批票。integration branch，集成分支：所有实现者最终并入的那一条。context pointer，上下文指针：指向规格、票、笔记、提交的引用，而不是粘贴全文。这些是我用普通话给说明页和技能文件里的词做的定义。

容易混淆的一点：这一项和 implement。implement 是你当调度，一张一张清上下文；implement-spec 是编排代理按图并行。另一处：和 to-tickets。没有阻塞边就先拆票。再一处：和 wizard。wizard 管人必须点的后台；这一项管已经可自动化建造的票图。

什么时候不用。第一，规格还没拆成带边的票。先 to-tickets。第二，只有一小块、没有真图。直接 implement。第三，套具不能并行子代理与 worktree。说明页写那时它只是更慢的 implement。第四，你想中途对半成品跑整份 code-review。说明页写会把未建票当成失败。第五，你要的是真正无人值守的确定性回路。用 Sandcastle 或脚本，不是这一项。

客户端的写法要分开。Claude Code 用斜杠 `/implement-spec`。说明页写 `disable-model-invocation`：代理不会自己伸手。Codex 里也可写作 `$implement-spec`，或直接描述要一次建造哪份规格。仓库 README 把它放在 Engineering。说明页没有另外写出一套 Codex 选择器的点选步骤。所以下面的示例只演示已经写明的斜杠。这些安装行来自今天看到的说明页和总览页，不是本课要你现在去执行的步骤。

<details>
  <summary>审查环、共享文件冲突、下一课</summary>
  <p>审查只在全部票落地后跑一次。若看到第二轮宽审查开始，说明页建议改成针对已修项的聚焦检查并停住。第一次审查找出真问题是预期；运行产出的是审查补完的草稿，不是直接可发货的成品。</p>
  <p>两个前沿票碰同一共享文件时，加阻塞边，或在探索笔记里钉死名字。worktree 推迟冲突到合并时，不消除冲突。</p>
  <p>GitHub 上阻塞计数可能要等 PR 合并才更新。中途让编排者按已并进集成分支的票自己算前沿。</p>
  <p>下一课进入 <code>handoff</code>。Engineering 栏在 implement-spec 处印完；Productivity 栏里 <code>grill-me</code> 已讲过，下一个尚未单讲的是 handoff。prototype 和 research 在目录里更靠前，本课不把游标退回到那里。</p>
</details>

## 示例
{: #example}

贯穿场景仍是前几课那台 ESP32 充电桩固件。你懂 OCPP 1.6。你不懂这些技能。上一课的模拟停在 wizard：人必须点的夹具钥阶段列表，确认前不落盘。眼下卡点不再是「后台怎么点」。卡点是：只读夹具客户端的规格与五张带阻塞边的票已经齐了，你却还在一张一张新开会话自己调度。若继续手动派 implement，五张票的解阻关系容易记乱；若让代理「你看着办把规格做完」，却没有任务图与集成分支，冲突会堆在同一工作树上。

不用 implement-spec 时，你会自己当调度，或在没有阻塞边时把所有票同时砸进主树。用了它、却在还没有票图时就让它「开跑」，说明页认为应先 to-tickets。用了它、却拿去写人必须点的密钥向导，说明页认为那是上一课的事。这就是这一课要你先看见的地方。

环境和前提：技能按作者的安装说明装好；追踪器已配置；套具能后台子代理与 worktree。本示例不要求你现在安装，也不要求你现在调用。你在读这一课，不在桩上操作，也不在开真实 PR。下面全部是模拟，不是在你的机器上、也不是在 WSL 里实测过的记录。

在哪里操作：若以后调用，是 Claude Code 的对话输入框。怎么调用：输入斜杠 `/implement-spec`，然后把下面这段粘贴进去。Codex 也可按说明页写 `$implement-spec`；本页没有给出选择器里要点哪一项，所以这里不演示点选。

本课不要现在真的送出这段。说明页写，真的调用会读规格与票、建集成分支、开 worktree，并可能开草稿 PR。下面先给你将要粘贴的字，再给你一段模拟的开口，然后停。

将要粘贴的输入：

<pre class="echo"><code>Implement the read-only OCPP fixture client spec.
Spec: docs/specs/fixture-client.md
Tickets are on the configured tracker with blocking edges.
Show the task graph and current frontier first.
Do not create the integration branch yet.
Do not open a PR.
Do not edit firmware files.
Stop after the frontier list for my confirmation.</code></pre>

最后几句是这一课加上的停。说明页自己的门就是「你输入 `/implement-spec` 才跑；按图并行」；「先别建分支、先别开 PR」是你的约束，用来把停点放在它改仓库之前。模拟里，它若按说明页的「先读图再派工」来开口，会像下面这样，然后就该停，而不是建 `feat/fixture-client`。

模拟回显，不是实测：

<pre class="echo"><code>Graph only. No branch created.
T1 parse frames (no blockers)
T2 map BootNotification (blocked by T1)
T3 map StatusNotification (blocked by T1)
T4 golden JSON fixtures (blocked by T2, T3)
T5 CLI smoke (blocked by T4)
Frontier now: T1
Confirm before I open the integration branch.</code></pre>

<p class="stop">停在调用之前，也停在任何集成分支创建、worktree 创建、PR 打开、固件编辑和接触器操作之前。本课的过关不输入这条斜杠去真的运行，不派子代理，不合并，也不审查半成品。若你以后在自己的对话里真的调用，先看它是在交出任务图与前沿，还是已经建了分支或改了文件；图放在你面前，就停。要写人点的向导脚本，是上一课的事。写一份可搬运的交接文档，是下一课 handoff 的事。写固件、刷桩、改继电器，仍不是这一课的输出。</p>

会看到什么：这一课若保持模拟，你只在纸上或对话草稿里看到任务图和当前前沿。仓库里没有新的集成分支。没有新的 worktree。没有草稿 PR。它不会去实现夹具客户端。你不会在这一课里看到 wizard 的脚本落盘，也不会看到 handoff 的临时文档。

你在纸上就能做出的最小产物是四行，不必运行技能。卡点：五张票的阻塞边要一次落地。建议前沿：先 T1。门：你确认图之前，不建集成分支。停点：审查只在全部票落地后；共享文件冲突先加边或钉名。这是演示用的草稿，不是已经提交的分支。

常见出错：你真的送出了这段，它还没等你确认就建了分支或开了 PR。先看 `git branch` 和远程是否多了草稿。有了，就还没停在任务图上。另一个常见出错，是规格还没拆票就调用。说明页写先 to-tickets。再一个出错，是中途对半成品跑整份 code-review。说明页写会把未建票当成失败。还有一个出错，是两个前沿票改同一配置文件却不加边。再一个出错，是问题其实要人点后台取钥，却停在这一项。那是上一课。

自检：看仓库有没有被这次阅读创建集成分支或 worktree，看对话里有没有在确认前就出现合并回显。这一课若保持模拟，两处都应该没有。复述里仍停在「任务图前沿并行、集成分支、全部落地后再审查」上。

过关标准：你能复述「它一次建造整份规格；票是任务图不是清单；前沿并行；每个实现者用 tdd；审查只在最后；没有边或没有并行套具就不要用它」。纸上有一张卡点、一份任务图、一个停在「确认前不建分支」的句子。仓库里没有被这次阅读改动的产品文件，也没有被这次阅读打开的 PR。你还没有给桩上电，也没有刷写。
