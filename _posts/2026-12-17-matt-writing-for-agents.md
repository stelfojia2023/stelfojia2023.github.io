---
layout: post
title: 第22课：写给代理读，默认先删
date: 2026-12-17 08:03:00 +0800
category: matt
tags:
  - Matt 技能课
---

writing-for-agents 不叫代理替你写长说明。它说你是作者，代理是读者；默认修补是删掉模型已经知道的空转句。这一课停在调用之前。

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

这一课讲 Matt Pocock 的技能 `writing-for-agents`。官方说明页是 <https://www.aihero.dev/skills-writing-for-agents>。官方技能文件是 <https://github.com/mattpocock/skills/blob/main/skills/productivity/writing-for-agents/SKILL.md>。仓库说明是 <https://github.com/mattpocock/skills/blob/main/README.md>。本课是本站的第 22 课。上一课是 wait-what。说明页把它放在 Productivity 栏，写的是：怎样写技能和其他代理会读的文档。本课只讲 `/writing-for-agents`。

未获准全文转载。每个来源只摘不超过 25 个英文词，其余用我的话说明。

说明页标题下的短摘：

> How to write skills and other documents agents read.

技能文件开头描述的短摘，不是和上一句连在一起的原文：

> Writing documents for agents. Use when creating or editing skills.

官方顺序我按 <https://www.aihero.dev/skills> 上印出的栏目核对，不按发布时间。这一页的 Productivity 栏，writing-for-agents 排在 wait-what 之后。wait-what 已在第 21 课讲过。teach、grill-me、handoff、to-questionnaire 已讲过。Shaping 栏里尚未单讲的 prototype、research 仍不倒回去重排。总览和说明页不一致时，跟说明页上的用法，下一课的目录位置跟总览栏的顺序。下一课因此进入 Reference 栏，是 `pr`，说明页在 <https://www.aihero.dev/skills-pr>。

说明页写：`writing-for-agents` 是写给代理看的文档的参考：技能、`AGENTS.md` 或 `CLAUDE.md`、规格、运行时提示、README，凡是代理会读的。格式可以不同，写法不能散。同一套杠杆让每次运行走同一过程，不要求每次产出同一结果。它的默认修补是删，不是再解释。让代理给另一个代理写说明时，它会花大量字解释模型已经知道的事；那些句子是 no-op（空转：占上下文却不改行为）。这份参考帮你把它们找出来，所以对已有文档和空白文件都有用。

说明页写：它在 v1.1 之前叫 `writing-great-skills`。新名字更贴它一贯的范围。几乎没有内容只适用于技能。技能专属机制（frontmatter、模型调用还是用户调用、路由技能）放在链接出去的 `SKILL-MECHANICS.md`，只有手头真是技能时才读。

说明页写，你输入 `/writing-for-agents`，或在创建、编辑技能、改 `AGENTS.md` / `CLAUDE.md` 时代理自己伸手。其他代理会读的文档（文档、规格、票、系统与 AFK 提示）用手调用。检验只有一句：代理读不读这份？指针点名、人粘贴、或仓库里已有，都算。要摸清仓里有什么，用 grill-with-docs。这份参考管的是「怎么读」，不是「仓里知道什么」。

说明页写，核心是两笔预算。Context load（上下文负载）：永远载入窗口的材料成本，例如 `AGENTS.md` 一行、技能描述。Cognitive load（认知负载）：你记住有哪些文档、何时伸手的成本；你是索引。不要把认知负载压到零，那是人的代理权的价钱。

说明页写的杠杆：context pointer（上下文指针）、information hierarchy（信息层级）、completion criteria（完成条件）、leading words（引导词）、pruning（修剪）。指针的措辞决定代理跟不跟得上，不是目标文件本身。层级是：文内步骤 → 文内参考 → 指针后的披露参考。完成条件防过早收工。引导词是模型预训练里已有的紧词，在正文里导执行，在指针里触发调用。修剪用单一真相源、相关性、逐句 no-op 检验，对付重复、沉积与膨胀。

说明页写，它在起作用时：文档越好越短，短到你吃惊；你能指出一个引导词，并看见它在不止一处改变行为；没有两处说同一意思；只在某一分支才需要的参考，坐在指针后面。

技能文件写明：写任何代理消费的文档时用同一套杠杆；若写的是技能，再读 `SKILL-MECHANICS.md`。它展开指针措辞、两笔预算、信息层级、完成条件、何时拆分、引导词与否定失败、以及修剪里的沉积与 no-op。

## 中文翻译与讲解
{: #explain}

先译短摘。说明页那句的意思是：怎样写技能和其他代理会读的文档。技能文件那句的意思是：为代理写文档；创建或编辑技能时用。我的理解：产出是把一份代理会读的稿子写短、写准，不是让代理替你写成一墙解释。

作者的说法是：你是作者，代理是读者；默认修补是删。我的理解：把它当成「审阅并删空转」，不要当成「再多写一层说明」。

不用它，会卡在这里：固件仓里要给代理写一份 OCPP 时间戳约定的 `AGENTS.md` 或技能稿。若你只说「写清楚一点」，代理常会补模型已经知道的背景，上下文变贵，行为不变。上一课 wait-what 是听不懂时当场重讲。这一课连「重讲」都不是主线。它先问：你是不是在写或改一份代理会读的文档。不是，就不要调用。

按说明页和技能文件合在一起的用法，做这六步。这六步是人怎样开车：

1. 确认卡点是「写给代理读的文档」，不是跟丢了要重讲，也不是只要更短的省略。
2. 打开那份技能、`AGENTS.md`、`CLAUDE.md`、规格或提示草稿。
3. 输入 `/writing-for-agents`（或按说明页让它在改这些文件时自己伸手）。
4. 看它是否用两笔预算、指针、层级、完成条件、引导词和 no-op 检验来改稿。
5. 删空转句整句删；有争议时跑文档看行为，不靠辩论。
6. 本课示例不停在真的调用，也不进入真的改仓库或接触设备。

术语。context load，上下文负载：永远占窗口的材料成本。cognitive load，认知负载：人记得有哪些文档、何时用的成本。context pointer，上下文指针：上下文里点名外部材料、并写出何时去取的那一行。no-op，空转：删了也不改变代理行为的句子。leading word，引导词：预训练里已有、用来锚行为的紧词。这些是我用普通话给说明页和技能文件里的词做的定义。

容易混淆的一点：这一项和「让代理替你写技能」。说明页写，单独让它写，往往会啰嗦；价值多半在用这份参考去审草稿。另一处：和 wait-what。后者事后重讲一句；writing-for-agents 改的是文档怎么写。再一处：和 grill-with-docs。后者摸清仓里有什么；这一项管读起来怎样。再一处：和 retro。说明页写，retro 在提议转向文件或技能前会加载这一项。

什么时候不用。第一，其实只是上一句没听懂。用上一课 wait-what。第二，要摸清仓里有什么。用 grill-with-docs。第三，不确定该用哪一项。用 ask-matt。第四，你其实在写给人读的对外宣传，代理根本不读。说明页的检验是「代理读不读」。第五，答案在别人脑子里。用 to-questionnaire。

客户端的写法要分开。Claude Code 用斜杠 `/writing-for-agents`。说明页写，改技能或 `AGENTS.md` / `CLAUDE.md` 时代理也可自己伸手。Codex 里也可按仓库的习惯写成 `$writing-for-agents`，或直接描述要按这份参考审一稿。说明页没有另外写出一套 Codex 选择器的点选步骤。所以下面的示例只演示已经写明的斜杠。这些安装行来自今天看到的说明页和总览页，不是本课要你现在去执行的步骤。

<details>
  <summary>旧名、下一课、两笔预算</summary>
  <p>旧名是 <code>writing-great-skills</code>。没有别名；请用新名重装。</p>
  <p>两笔预算：上下文负载尽量推到指针后面；认知负载留给人做索引。</p>
  <p>下一课是 <code>pr</code>。总览里 Productivity 栏结束后，Reference 栏第一项是它。prototype 和 research 在目录里更靠前，本课不把游标退回到那里。</p>
</details>

## 示例
{: #example}

贯穿场景仍是前几课那台 ESP32 充电桩固件。你懂 OCPP 1.6。你不懂这些技能。上一课的模拟停在 wait-what：代理已按模拟重讲时间戳单位，确认前不改固件。眼下卡点不再是「上一句没听懂」。卡点是：你要给代理写一段关于 BootNotification 时间戳单位的 `AGENTS.md` 指针或技能稿，草稿里塞满模型已经知道的 HTTP 背景。若你只回「写短一点」，说明页认为它可能只剪字，却剪掉完成条件。若其实只是跟丢了，说明页认为该用 wait-what。这里是在写代理会读的文档，该用这一项。

不用 writing-for-agents 时，你会留下一墙空转解释，或让它「精简」时误删行为。用了它、却把它当成「让代理替你写成完整教程」，说明页认为机制点错了。用了它、却在其实只是跟丢的时候调用，说明页认为该用 wait-what。这就是这一课要你先看见的地方。

环境和前提：技能按作者的安装说明装好。本示例不要求你现在安装，也不要求你现在调用。你在读这一课，不在桩上操作，也不在写真实的仓库文件。下面全部是模拟，不是在你的机器上、也不是在 WSL 里实测过的记录。

在哪里操作：若以后调用，是 Claude Code 的对话输入框，工作目录仍是当前固件仓。怎么调用：输入斜杠 `/writing-for-agents`。说明页没有给出 Codex 选择器里要点哪一项，所以这里不演示点选。

本课不要现在真的送出这段。说明页写，真的调用会按两笔预算和 no-op 检验改稿。下面先给你将要粘贴的字，再给你一段模拟的审阅结果，然后停。

将要粘贴的输入：

<pre class="echo"><code>/writing-for-agents
Review this AGENTS.md pointer draft for BootNotification
timestamp units. Delete no-ops. Prefer a leading word.
Keep completion criteria checkable. Do not edit firmware.
Do not flash the charger. Stop after the revised draft.</code></pre>

最后几句是这一课加上的停。说明页自己的门就是「审代理会读的文档；默认删空转；用杠杆」；「先别改固件、先别刷桩」是你的约束，用来把停点放在它碰产品和设备之前。模拟里，它若按说明页的「删空转并 sharpen 指针」来开口，会像下面这样，然后就该停，而不是改固件仓。

模拟回显，不是实测：

<pre class="echo"><code>Revised pointer (draft):
When BootNotification timestamps disagree, treat unit as
a tight glossary decision: seconds vs milliseconds must
be named before comparing fields. Done when GLOSSARY.md
has one authoritative unit line. I did not edit firmware.</code></pre>

<p class="stop">停在调用之前，也停在任何固件仓写入、刷写和接触器操作之前。本课的过关不输入这条斜杠去真的运行，也不代写产品代码。若你以后在自己的对话里真的调用，先看它交回的是删了空转、带完成条件的短稿，还是又变长的解释、或已经改到固件仓；短稿放在你面前，就停。要重讲上一句，是上一课的事。要摸清仓里有什么，是 grill-with-docs 的事。写固件、刷桩、改继电器，仍不是这一课的输出。</p>

会看到什么：这一课若保持模拟，你只在纸上或对话草稿里看到一段更短的指针稿。固件仓没有新文件。你不会在这一课里看到 wait-what 的重讲，也不会看到已经打开的 PR 正文。

你在纸上就能做出的最小产物是四行，不必运行技能。卡点：写给代理读，不是跟丢了。动作：`/writing-for-agents`。门：删空转；两笔预算；完成条件可检查。停点：确认前不改固件、不刷桩。这是演示用的草稿，不是已经落盘的 `AGENTS.md`。

常见出错：你真的送出了这段，它只删形容词，却留下空转句。说明页写这时应整句删。另一个常见出错，是其实只是跟丢，却调用了它。那是上一课。再一个出错，是让它「精简」时剪掉完成条件。还有一个出错，是把示例当成已在你的 WSL 实测。

自检：看固件仓有没有被这次阅读写入，看对话里有没有开始代刷桩。这一课若保持模拟，两处都应该没有。复述里仍停在「你写、代理读；默认删；空转占上下文却不改行为」上。

过关标准：你能复述「它审的是代理会读的文档；默认修补是删；和 wait-what、grill-with-docs、让代理代写长说明差在哪；不要在写指针时只回写短一点」。纸上有一张卡点、一个 `/writing-for-agents`、一个停在「确认前不改固件」的句子。仓库里没有被这次阅读改动的产品文件。你还没有给桩上电，也没有刷写。
