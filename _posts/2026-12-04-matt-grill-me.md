---
layout: post
title: 第9课：先把松散想法问到能承诺
date: 2026-12-04 08:03:00 +0800
category: matt
tags:
  - Matt 技能课
---

grill-me 把一个还松的想法，用多轮提问问到你自己能承诺。它不写文件，不留工作区；唯一结果是你脑子里更清楚的版本。你自己输入 `/grill-me`，代理不会自己去拿它。这一课停在调用之前。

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

这一课讲 Matt Pocock 的技能 `grill-me`。官方说明页是 <https://www.aihero.dev/skills-grill-me>。官方技能文件是 <https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md>。底层面试循环另见 <https://www.aihero.dev/skills-grilling>。仓库说明是 <https://github.com/mattpocock/skills/blob/main/README.md>。本课是本站的第 9 课。上一课是 retro。主链在第 8 课收束后，按目录进入 Shaping；说明页与问卷页把这一节的入口写成 `/grill-me`。

未获准全文转载。每个来源只摘不超过 25 个英文词，其余用我的话说明。

说明页的短摘：

> It is stateless. It writes no files.

技能文件的短摘：

> A relentless interview to sharpen a plan

官方顺序我按说明页上印出的对照表核对，不按发布时间。说明页把三种 grilling 入口写成：任何主题、任何地方用 `grill-me`；要对齐代码库用 `grill-with-docs`；大到单会话装不下用 `wayfinder`。`grill-with-docs` 已在第 3 课讲过。本课只讲无状态的 `/grill-me`。下一课按同一张表进入 `wayfinder`，说明页在 <https://www.aihero.dev/skills-wayfinder>。总览页推荐名单与说明页对照表不一致时，跟说明页这一课印出的表。implement-spec 仍是另一条路，不提前。

技能文件几乎只有一行：调用底层技能 `grilling`。说明页写：你自己输入 `/grill-me`；代理不会自己去拿它。要在新对话里开始，不要叠在代理已经写好的计划上。关掉 plan mode，免得它急着出计划，而你要的是继续提问。

## 中文翻译与讲解
{: #explain}

先译短摘。说明页那句的意思是：它无状态，不写文件。技能文件那句的意思是：一场咬住不放的访谈，用来把计划磨锋利。

作者的说法是：你有一个值得认真对待、却还没想清楚的想法时，就启动它。它按轮次问。每一轮问的是整条 frontier——所有前置条件你已经定下来的问题——所以它不会问依赖尚未听到的答案的题。会话结束时，frontier 空了：每个分支都走过，没有未说出口的假设。它不替你做决定。被动连说「同意、同意」四十次，会带走一份看起来很确定、其实是你点头点出来的计划。不可靠谈话解决的问题，例如「一个长页还是三页」「交互该有什么感觉」，说明页叫做 ungrillable：停下来，用 prototype 做出扔掉的版本，再回来用一句话回答。我的理解：把它当成「先把承诺问出来」，不要把它当成「让代理替你写完规格」。

不用它，会卡在这里：你只有一句「给桩加个状态上报」，代理却已经开始改文件。或者你把还没想清的范围丢进 to-spec，规格写得很满，你却答不上为什么这样切。说明页写：若已经能精确说明那件事，你就不需要 grill。模糊不是等待的理由，因为这场会话就是来去掉模糊的。

按说明页合在一起的用法，做这五步：

1. 开一场新对话。关掉 plan mode。你自己输入 `/grill-me`。说明页写，代理不会自己去拿它。
2. 交出一个还松、但值得认真对待的想法。主题不必是代码。它可以是功能、产品方向、商业决定或一篇写作。
3. 按轮次回答 frontier 上的整组问题。可以按编号答。不同意推荐答案时，把不同意说清楚。不知道就说不知道；说明页把「I don't know」写成真答案，也常是该去 prototype 的信号。
4. 你负责范围。问题太粗就推回去。范围在漂就叫停。不要用点头填满一场长会话。
5. frontier 空了就停。若后面要写成规格，说明页写：不要新开一场丢掉上下文，把同一场对话直接交给 to-spec。本课示例不停在 to-spec。

术语。无状态，是不写 `GLOSSARY.md`、不写 ADR、不留工作区文件；结果只在你的决定里。frontier，是前置已定、现在可以问的那一组问题。round，是一整条 frontier 的一次问答，不是一次只挤出一个问题的默认节奏。ungrillable，是谈话解决不了、要先看到东西才能答的问题。这些是我用普通话给说明页里的词做的定义。

容易混淆的一点：grill-me 和 grill-with-docs。说明页写，访谈本身一样；差别只在可移植性——grill-me 不需要仓库、不写文件；grill-with-docs 会读代码，并把学到的写进 `GLOSSARY.md` 与 ADR。另一处容易混的是它和 wayfinder。wayfinder 用于单会话装不下的大努力，把决定画成地图再在票里 grilling；不是「grill-me 的加强版默认项」。再一处：它不是让代理在 plan mode 里赶一份计划。说明页要求把 plan mode 关掉。

什么时候不用。第一，你已经能精确说明要做什么。第二，你人在仓库里，并且希望状态留下来。用 grill-with-docs。第三，努力大到一个会话装不下。用 wayfinder。第四，问题是观感或手感，谈话答不了。停 grilling，去 prototype。第五，你其实想让它现在就写规格或改代码。说明页把写规格放在会话之后的可选项，不是这一技能的本意。

客户端的写法要分开。Claude Code 用斜杠，官方说明页写的调用就是输入 `/grill-me`。仓库 README 里，Claude Code 的安装行是 `claude plugin install mattpocock-skills@claude-plugins-official`，Codex 是先 `codex plugin marketplace add mattpocock/skills`，再 `codex plugin add mattpocock-skills@mattpocock`。技能总览页上的安装行和 README 不是同一句。总览页写的是 `npx skills@latest add mattpocock/skills`，以及 `claude plugins install mattpocock-skills`。说明页没有另外写出一套 Codex 选择器的点选步骤。所以下面的示例只演示已经写明的斜杠，不把某种我没有在这页上看到的选择器说法，写成官方命令。这些安装行来自今天看到的 README 和总览页，不是本课要你现在去执行的步骤。

<details>
  <summary>一轮要问多少；模型选哪个；答完后去哪</summary>
  <p>说明页按轮次计，不按问题个数计。四十六问、四轮，是普通会话。结束条件是 frontier 空了。若问到两百问，通常是范围太大：先拆小，再分别 grill。上下文塞满后会掉进 dumb zone，问题变差。</p>
  <p>想改回一次一问，说明页给出的写法是在全局 <code>CLAUDE.md</code> 里加：When grilling, ask one question at a time.</p>
  <p>模型比多数技能更要紧。grilling 依赖模型自己对系统怎么坏的知识，说明页建议用你最好的那一档。实现多半跟着上下文走，那里可以用更便宜的模型。</p>
  <p>怎样才算它在工作：你有不同意；问题按轮次来，后轮明显建在你前面的答案上；你被问到一个自己原先没察觉的决定；结束时你能向不在场的人辩护每一个选择。</p>
</details>

## 示例
{: #example}

贯穿场景仍是前几课那台 ESP32 充电桩固件。你懂 OCPP 1.6。你不懂这些技能。上一课的模拟停在 retro 只提议、等你选。眼下还没有一份写清的规格。你只有一句松的想法：接触器吸合时要不要发 StatusNotification，以及失败时桩侧怎样让人看得懂。卡点不是实现，也不是审差异。卡点是：若不先问到能承诺的边界，代理会把「上报」理解成改协议、改中央系统或改硬件。

不用 grill-me 时，你会把那句松想法直接丢进实现或 to-spec。用了它、却在旧对话上叠着代理已写好的计划开问，说明页认为起点错了。用了它、却打开 plan mode 让它赶计划，说明页认为它走错了节奏。这就是这一课要你先看见的地方。

环境和前提：技能按作者的安装说明装好。本示例不要求你现在安装，也不要求你现在调用。你在读这一课，不在桩上操作。下面全部是模拟，不是在你的机器上、也不是在 WSL 里实测过的记录。

在哪里操作：若以后调用，是 Claude Code 的对话输入框，而且是新对话。怎么调用：输入斜杠 `/grill-me`，然后把下面这段粘贴进去。Codex 的官方安装命令见上一节；本页没有给出选择器里要点哪一项，所以这里不演示点选。

本课不要现在真的送出这段。说明页没有一个停在「只提问、不写文件」之后的额外批准闸门；它的设计本身是无状态，但真的调用仍会开始一轮提问。下面先给你将要粘贴的字，再给你一段模拟的开口，然后停。

将要粘贴的输入：

<pre class="echo"><code>Idea only: when the contactor closes on this ESP32 charger,
I may want a StatusNotification that an operator can trust.
I have not decided scope, failure behavior, or whether the
central system must change.
Do not write files.
Do not edit firmware.
Do not draft a spec yet.
Ask grill rounds until I can commit, then stop.</code></pre>

最后几句是这一课加上的停。说明页自己的步骤已经是「问到能承诺、不写文件」；「先别写规格」是你的约束，用来把停点写清楚。模拟里，它若按说明页的「无状态、按轮次问 frontier」来开口，会像下面这样，然后就该停在等你答，而不是改仓库。

模拟回显，不是实测：

<pre class="echo"><code>Fresh session. Stateless grilling.
I will not write files or edit firmware.
Round 1 will ask only the frontier I can ask now.
Waiting for your answers before any later round.</code></pre>

<p class="stop">停在调用之前，也停在任何写入之前。本课的过关不输入这条斜杠去真的运行，不创建提交，不修改源文件，不写 GLOSSARY.md，不写 ADR，不编译，不给充电桩刷写，也不让接触器吸合。若你以后在自己的对话里真的调用，先确认是新会话、plan mode 已关；不可靠谈话解决的问题改去 prototype；答完若要规格，再把同一场对话交给 to-spec。写固件、刷桩、改继电器，仍不是这一课的输出。</p>

会看到什么：这一课若保持模拟，你只在纸上或对话草稿里看到那段复述。仓库里没有新的改动。它不会去写 StatusNotification 的实现。你不会在这一课里看到它真的写下规格文件。wayfinder 是下一课的事。

常见出错：你真的送出了这段，它开始改固件或写规格。先看工作区有没有产品文件变动。有，就还没停在「只提问」。另一个常见出错，是在旧对话上接着问，上下文里已有代理写好的计划。说明页要求新对话。再一个出错，是整场只回「同意」。说明页把那叫被动，结果虚确定。还有一个出错，是把观感类问题硬问到底。说明页要你停下来去做扔掉的原型。

自检：看有没有新的提交，看有没有新的文档文件。这一课若保持模拟，两处都应该没有。复述里仍是按轮次提问，并且在等你答。

过关标准：你能复述「无状态，不写文件；你自己输入；按轮次问 frontier；你负责范围；不可谈的去 prototype；同一场再交给 to-spec」。仓库里没有被这次阅读改动的文件，也没有新的提交。你还没有给桩上电，也没有刷写。
