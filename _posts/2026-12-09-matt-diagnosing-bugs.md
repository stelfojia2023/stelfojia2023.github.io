---
layout: post
title: 第14课：先有变红的命令，再谈假说
date: 2026-12-09 08:03:00 +0800
category: matt
tags:
  - Matt 技能课
---

diagnosing-bugs 对难查的缺陷或性能回退走六阶段：建复现、收小、排假说、加探针、带着回归测试修、再清理。它不许代理在紧反馈环存在之前先立理论：必须先有一条已经跑过、能对这个 bug 变红、修好后变绿的命名命令。没有这条命令，就没有第 2 阶段。这一课停在调用之前。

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

这一课讲 Matt Pocock 的技能 `diagnosing-bugs`。官方说明页是 <https://www.aihero.dev/skills-diagnosing-bugs>。官方技能文件是 <https://github.com/mattpocock/skills/blob/main/skills/engineering/diagnosing-bugs/SKILL.md>。仓库说明是 <https://github.com/mattpocock/skills/blob/main/README.md>。本课是本站的第 14 课。上一课是 improve-codebase-architecture。说明页把它写成随时可取用的独立项：东西坏了就开，修完并带上回归测试就结束；不保留状态，也不需要事先准备。本课只讲 `/diagnosing-bugs`。

未获准全文转载。每个来源只摘不超过 25 个英文词，其余用我的话说明。

说明页的短摘：

> It will not let the agent form a theory until a tight feedback loop exists

技能文件所在目录与说明页一致；说明页把第 1 阶段写成唯一真正难的阶段，并列出从失败测试到人工脚本等多种建环办法。另一处短摘，不是连在一起的原文：

> Into Phase 2: A named command, already run and pasted with its output

官方顺序我按说明页上印出的位置核对，不按发布时间。说明页的 Where it fits 写：它是独立项；ask-matt 会把「Something's broken」指到这里。两个邻居要紧：retro 在修完之后同一会话里跑，问什么本可挡住这个 bug，但 diagnosing-bugs 自己不会去调 retro；triage 在原始报告来自别人时先做浅层确认，做的是第 1–2 阶段的浅版本。说明页「When to reach for it」表里还写：无具体症状的瓶颈审计不用它；未确认的原始报告先 triage；丢弃式设计问题用 prototype；计划内行为先写测试用 tdd；没有好缝可锁时，自己开 improve-codebase-architecture。易混邻居里，improve-codebase-architecture、retro 已讲过；另一项尚未单讲、并且会在原始报告尚未确认时先走的是 triage。总览页推荐名单有 `/triage`；总览和说明页不一致时，跟说明页。下一课因此进入尚未单讲的 `triage`，说明页在 <https://www.aihero.dev/skills-triage>。

说明页写：可自己输入 `/diagnosing-bugs`，也可由模型在任务合适时伸手；触发词包括 diagnose、debug this，或报告里说坏了、抛错、失败、变慢。它故意又慢又彻底，所以不适合只要一句话答复的问题。最常被投诉的是：只想听直接答案时，它仍去建复现。议题里多人报告过；在修复发布前，变通办法是明说「just answer this, don't diagnose」，或在 harness 里关掉它的 model invocation。

说明页写，阶段是门，不是清单。进第 2 阶段：已有命名命令且贴过红输出。进第 3：复现已复现并收小。进第 4：3–5 条可证伪假说已排好并先给你看。进第 5：探针一次只动一个变量，调试日志带统一标签如 `[DEBUG-a4f2]`。完成：原复现不再复现，探针已删，提交说明点名哪条假说对了。第 5 阶段有一条例外：回归测试应写在修复前，但只在正确的缝存在时；缝太浅就明说，把缺缝本身记成发现，而不是写一份假安心的测试。

## 中文翻译与讲解
{: #explain}

先译短摘。说明页那句的意思是：在紧反馈环存在之前，它不让代理立理论。进第 2 阶段那句的意思是：必须有一条命名命令，已经跑过，并把输出贴出来，这条命令要能对这个 bug 变红。

作者的说法是：拿到 bug 报告后，编码代理的默认动作是读代码并猜测；这个技能挡住那条路。环不是目标；紧才是：快（秒级）、确定（每次同一裁决）、尖（断言你的精确症状，不是「没崩」）、代理能独自跑。偶发 flake 的目标不是干净复现，而是把再现率抬到够高再查。我的理解：把它当成「先锁红绿环，再允许假说」，不要当成「让代理读完源码就开口猜根因」。

不用它，会卡在这里：桩上 StartTransaction 偶发超时，有人已经在猜接触器时序，有人在猜中央系统。没有一条能红能绿的命名命令，对话里会先堆理论，再临时改固件。上一课找加深候选；这一课负责锁住「已经能叫出名字的缺陷」。

按说明页合在一起的用法，做这五步。这五步是人怎样开车。说明页写它自己会建环、收小、排假说：

1. 确认你要的是诊断，不是一句话建议。原始报告还没确认，先 triage。只要加深候选，用上一课。计划内行为先写测试，用 tdd。
2. 输入 `/diagnosing-bugs`，或让它在「debug this」类任务上自己伸手。先描述可观察的症状，不要先塞根因。
3. 等它给出一条命名命令和红输出。还没有这条，就停在第 1 阶段；说明页写它应停下说明试过什么，并问你要环境、产物或临时探针权限，而不是继续猜。
4. 看它是否先收小复现，再给你 3–5 条带预测的假说。第 3 阶段有人检点：假说列表先给你看；你不在场时它可按自己的排序继续。
5. 修好后检查：原命令变绿、调试标签能被 grep 清掉、提交点名假说。要问「本可怎样挡住」，同一会话再开 retro；本课示例不停在真的调用，也不进入修固件。

术语。tight feedback loop，紧反馈环：一条已命名、已跑过、能红能绿的命令。repro，复现：能稳定或高概率打出症状的最小步骤。hypothesis，假说：带可证伪预测的候选解释。instrumentation，探针：为检验预测而加的临时日志或测量，须带统一标签以便清理。regression test，回归测试：锁住这次真实调用形态的测试。这些是我用普通话给说明页里的词做的定义。

容易混淆的一点：这一项和 triage。triage 回答「是不是真的、大概在哪」；这一项找根因。说明页写两者正文尚未互相点名，但 triage 的验证常能给第 1 阶段原料。另一处：和 improve-codebase-architecture。没有好缝可锁时，回到上一课开调查，而不是硬写浅测试。再一处：和 tdd。tdd 是计划内行为先测；这一项是对着已知失败建环。说明页还写：它不会在写修复前再问你一次是否同意根因；若要这道门，调用时自己说。

什么时候不用。第一，你只要一句话解释，不要完整诊断。明说别 diagnose，或关 model invocation。第二，你在做无具体症状的性能巡检。说明页写它不审计。第三，报告还是别人丢来的原始单。先 triage。第四，问题是设计题，要丢弃式原型。用 prototype。第五，你已经知道该先写哪条行为测试。用 tdd。

客户端的写法要分开。Claude Code 用斜杠，官方说明页写的调用就是输入 `/diagnosing-bugs`。它也是 model-invoked，任务合适时代理可自己伸手。仓库 README 把它放在 Engineering 的 model-invoked 一列。README 里，Claude Code 的安装行是 `claude plugin install mattpocock-skills@claude-plugins-official`，Codex 是先 `codex plugin marketplace add mattpocock/skills`，再 `codex plugin add mattpocock-skills@mattpocock`。总览页另有 `npx skills@latest add mattpocock/skills`。说明页没有另外写出一套 Codex 选择器的点选步骤。所以下面的示例只演示已经写明的斜杠。这些安装行来自今天看到的 README 和总览页，不是本课要你现在去执行的步骤。

<details>
  <summary>误触发、密钥、扫描误报、下一课</summary>
  <p>误触发：说明页写这是最多人投诉的问题；在修复发布前，先说「just answer, don't diagnose」。</p>
  <p>密钥：它会要求粘贴调用与输出，并可能要 HAR、日志、coredump；正文尚未要求脱敏。公开前把脱敏当成你的事。</p>
  <p>安全扫描：Snyk 等可能因附带的 <code>hitl-loop.template.sh</code> 与 curl 说明而标高风险；说明页写这是误报，脚本本身主要是人机问答提示。</p>
  <p>旧名 <code>/diagnose</code> 在 v1.0.0 已改成 <code>/diagnosing-bugs</code>。下一课进入 <code>triage</code>。说明页把它写成原始报告尚未确认时的前门。</p>
</details>

## 示例
{: #example}

贯穿场景仍是前几课那台 ESP32 充电桩固件。你懂 OCPP 1.6。你不懂这些技能。上一课的模拟停在 improve-codebase-architecture 只出加深候选：接触器命令模块进了 Strong。眼下卡点不再是「先加深哪一块」。卡点是：现场报告 StartTransaction 后，状态偶发停在 Preparing，接触器有时不吸合；若直接说「帮我修」，代理可能先改时序猜根因。

不用 diagnosing-bugs 时，你会让它「看看为什么接触器不吸合」，它可能读完状态机就开口改。用了它、却在还没有红命令时问「你觉得是哪一层」，说明页认为它越界了：没有环就没有第 2 阶段。用了它、却在假说还没给你看时就开始加日志乱打，说明页认为跳过了门。这就是这一课要你先看见的地方。

环境和前提：技能按作者的安装说明装好。本示例不要求你现在安装，也不要求你现在调用。你在读这一课，不在桩上操作。下面全部是模拟，不是在你的机器上、也不是在 WSL 里实测过的记录。

在哪里操作：若以后调用，是 Claude Code 的对话输入框。怎么调用：输入斜杠 `/diagnosing-bugs`，然后把下面这段粘贴进去。Codex 的官方安装命令见上一节；本页没有给出选择器里要点哪一项，所以这里不演示点选。

本课不要现在真的送出这段。说明页写，真的调用会建复现、加探针，并可能改代码。下面先给你将要粘贴的字，再给你一段模拟的开口，然后停。

将要粘贴的输入：

<pre class="echo"><code>Diagnose this ESP32 OCPP 1.6 symptom only:
after StartTransaction, status sometimes
stays Preparing and contactor does not close.
Build one named command that goes red on
this symptom. Paste the red output.
Do not form a root-cause theory yet.
Do not edit firmware until Phase 5.
Stop after the red command exists.</code></pre>

最后几句是这一课加上的停。说明页自己的门就是「先有红命令」；「先别改固件」是你的约束，用来把停点放在它动手改产品代码之前。模拟里，它若按说明页的「先环后假说」来开口，会像下面这样，然后就该停，而不是改仓库。

模拟回显，不是实测：

<pre class="echo"><code>Phase 1 only. Named command:
./scripts/repro-preparing-stuck.sh --seed 17
Exit 1 (red). Last lines:
StatusNotification: Preparing
Contactor: open
Expected: Charging + closed within 2s
No hypothesis yet. No firmware edited.
Need this loop green after the fix.</code></pre>

<p class="stop">停在调用之前，也停在任何固件编辑之前。本课的过关不输入这条斜杠去真的运行，不打开产品文件来改，不进入假说测试后的提交，不编译，不给充电桩刷写，也不让接触器吸合。若你以后在自己的对话里真的调用，先看它是在交出红命令，还是已经开始猜根因改固件；红命令和输出贴出来，就停。要处理别人丢来的原始工单，是下一课 triage 的事。写固件、刷桩、改继电器，仍不是这一课的输出。</p>

会看到什么：这一课若保持模拟，你只在纸上或对话草稿里看到命名命令和红输出。仓库里没有新的修复。它不会去实现第二件接触器适配器。你不会在这一课里看到 to-tickets。triage 是下一课的事。

你在纸上就能做出的最小产物是四行，不必运行技能。症状：StartTransaction 后偶发停在 Preparing、接触器不吸合。环：一条命名命令，红时必须打出该症状。门：没有红输出就不开假说。停点：红命令存在之前，不改固件。这是演示用的草稿，不是已经写进仓库的复现脚本。

常见出错：你真的送出了这段，它还没红命令就开始写根因。先看对话里有没有贴出命令与红输出。没有，就还没停在第 1 阶段。另一个常见出错，是环很慢或不稳定，你却当成已经紧。说明页写：30 秒还 flake 的环，几乎等于没有。再一个出错，是缝太浅仍写回归测试充门面。说明页要它明说缺缝。还有一个出错，是问题其实是别人刚丢来的原始单，却用这一项去做完整根因。那是下一课。

自检：看有没有被改过的固件文件，看对话里有没有在红命令之前就出现根因段落。这一课若保持模拟，两处都应该没有。复述里仍停在红命令上，并且写明还没有进入假说测试。

过关标准：你能复述「它先要一条能红能绿的命名命令；没有环就没有第 2 阶段；假说要可证伪并先给你看；探针带统一标签；缺缝就明说而不是写浅测试；model-invoked，也可自己输入斜杠」。纸上有一个症状、一条命名命令、一个停在「先红后假说」的句子。仓库里没有被这次阅读改动的产品文件。你还没有给桩上电，也没有刷写。
