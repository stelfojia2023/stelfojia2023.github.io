---
layout: post
title: 第21课：上一句没听懂，就让它重讲
date: 2026-12-16 08:03:00 +0800
category: matt
tags:
  - Matt 技能课
---

wait-what 不叫代理「再短一点」。它说你这边已经跟丢了，请它补上缺的前提，用明白的话重讲。这一课停在调用之前。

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

这一课讲 Matt Pocock 的技能 `wait-what`。官方说明页是 <https://www.aihero.dev/skills-wait-what>。官方技能文件是 <https://github.com/mattpocock/skills/blob/main/skills/productivity/wait-what/SKILL.md>。仓库说明是 <https://github.com/mattpocock/skills/blob/main/README.md>。本课是本站的第 21 课。上一课是 teach。说明页把它放在 Productivity 栏，写的是：让代理用明白的英语把刚才那句再说一遍。本课只讲 `/wait-what`。

未获准全文转载。每个来源只摘不超过 25 个英文词，其余用我的话说明。

说明页标题下的短摘：

> Ask the agent to say that again, in plain English.

技能文件开头描述的短摘，不是和上一句连在一起的原文：

> Stop. That last message did not land: re-pitch it.

官方顺序我按 <https://www.aihero.dev/skills> 上印出的栏目核对，不按发布时间。这一页的 Productivity 栏，wait-what 排在 teach 之后。teach 已在第 20 课讲过。grill-me、handoff、to-questionnaire 已讲过。Shaping 栏里尚未单讲的 prototype、research 仍不倒回去重排。总览和说明页不一致时，跟说明页上的用法，下一课的目录位置跟总览栏的顺序。下一课因此仍在 Productivity 栏，是 `writing-for-agents`，说明页在 <https://www.aihero.dev/skills-writing-for-agents>。

说明页写：你输入 `wait-what`，是因为刚才那条消息你没听懂。代理会把刚才说的内容重新讲一遍：补上你缺的上下文，用明白的英语写，并尽量用项目 `GLOSSARY.md` 里的词。技能正文只有三行。那是设计，不是半成品。反冗长的技能若写得很长，模型往往照着长度继续啰嗦；这一项只有一个精确的引导词。

说明页写，你输入 `/wait-what` 才调用；代理不会自己伸手，也不该自己伸手。只有你知道自己从哪一句开始跟丢。一发现自己在扫读，就用：例如代理发明了行话、一句塞五个缩写，或解释了一个你从未见过的前提。它修的是你已经在进行的对话。若要在行话进来之前先建共用词，用 `grill-with-docs`。

| 你想要… | 伸手去用 |
| --- | --- |
| 上一句没听懂，要重讲清楚 | `wait-what` |
| 先把共用词写进词汇表 | grill-with-docs |
| 跨多次会话学一个主题 | teach |
| 磨利你已有的想法 | grill-me |
| 不确定该用哪一项 | ask-matt |

说明页写，引导词是 `wait`。「写短一点」管的是代理的输出；模型常会剪字，却把你丢得更远。`wait` 管的是你的状态：你在这里已经听不懂了。听见「简短」的代理写碎片；听见「等等，你把我弄丢了」的代理会退后一步再讲。流行的反啰嗦指令多半点名输出：`/tldr`、`/no-fluff`、`/talk-normal`。模型会矫枉过正，句子更短却并不更清楚。点名听的人，是同时要更少的字和缺掉的前提。技能说的是重讲 *that*，不是死盯「上一段」；把你弄丢的通常比一段更大，代理自己决定回溯多远。

说明页写，正文会复用你全局 `CLAUDE.md` 和项目 `GLOSSARY.md` 里已有的引导词。ASD-STE100 Simplified Technical English 定语域；ubiquitous language（通用语言：项目里约定好的名词）提供名词。技能、`CLAUDE.md` 与 `GLOSSARY.md` 共用同一套 token，所以调用它不是新指令，而是提醒代理已经答应过的一条。若没有 `GLOSSARY.md`（也没有 `GLOSSARY-MAP.md` 指向当前上下文该用的那一份），技能仍可用；你只是少了领域词汇那一半。

说明页写，它在起作用时：重讲更短也更清楚，不是更短更硬；它补上你缺的前提，而不是只删字；项目名词替回它发明的词；你可以连用两次，它不会滑成干巴巴的省略。

它可在任何对话、任何其他技能里随时伸手。它事后修一条消息。真正的事前修复是 `grill-with-docs`：一场拷问里顺手跑 domain-modeling，把双方用词记进 `GLOSSARY.md`。不确定时问 ask-matt。

技能文件写明 `disable-model-invocation: true`，正文要求：停住；刚才那句没落地，重新讲；给一点上下文；用 ASD-STE100 Simplified Technical English；用 `GLOSSARY.md` 里的通用语言（多份词汇表时跟 `GLOSSARY-MAP.md`）。

## 中文翻译与讲解
{: #explain}

先译短摘。说明页那句的意思是：请代理用明白的英语把刚才那句再说一遍。技能文件那句的意思是：停。上一句没落地：重新讲。我的理解：产出是当场重讲，不是另开教学仓，也不是把输出剪成碎片。

作者的说法是：这一项站在「听的人已经跟丢」的线上。点名的是你的状态，不是「再短一点」。我的理解：把它当成「叫停并补前提」，不要当成「强制缩写」。

不用它，会卡在这里：固件仓里关于 OCPP 1.6 时间戳单位的对话，代理已经甩出一串自造缩写和未说明的前提。若你只回「写短一点」，它可能交出更碎的句子，你仍不知道前提是什么。上一课 teach 是跨会话建课。这一课连「建课」都不是主线。它先问：你是不是已经听不懂上一句。不是，就不要调用。

按说明页和技能文件合在一起的用法，做这六步。这六步是人怎样开车：

1. 确认卡点是「上一句没听懂」，不是要学新课，也不是只要更短的省略。
2. 仍留在当前对话；不必另开教学仓。
3. 输入 `/wait-what`。
4. 看重讲是否补上缺的前提，是否用明白的话，是否回到 `GLOSSARY.md` 里的词。
5. 若仍不懂，可以再调用一次；应仍是清楚，而不是更干的省略。
6. 本课示例不停在真的调用，也不进入真的改仓库或接触设备。

术语。re-pitch，重讲：把刚才没落地的内容换一种说法再讲一遍。plain English，明白的英语：少行话、补前提。ubiquitous language，通用语言：项目里约定好、写在词汇表里的名词。ASD-STE100，一种限制英语写法，用来压低含混。这些是我用普通话给说明页和技能文件里的词做的定义。

容易混淆的一点：这一项和「写短一点」。后者常剪字；wait-what 要求补上下文。另一处：和 grill-with-docs。后者事前建词；wait-what 事后修一句。再一处：和 teach。teach 建跨会话课程；wait-what 不替代它。再一处：和 ask-matt。不确定用哪一项时先路由；已经确定是跟丢了，才用这一项。

什么时候不用。第一，其实要学一个跨周主题。用上一课 teach。第二，行话还没出现，想先建共用词。用 grill-with-docs。第三，只是磨利已有想法。用 grill-me。第四，你其实听懂了，只是想看它少打几个字。说明页认为「写短一点」会剪错地方。第五，答案在别人脑子里。用 to-questionnaire。

客户端的写法要分开。Claude Code 用斜杠 `/wait-what`。说明页写代理不会自己伸手，技能文件用 `disable-model-invocation` 标成不让模型自己调用。Codex 里也可按仓库的习惯写成 `$wait-what`，或直接描述要重讲上一句。说明页没有另外写出一套 Codex 选择器的点选步骤。所以下面的示例只演示已经写明的斜杠。这些安装行来自今天看到的说明页和总览页，不是本课要你现在去执行的步骤。

<details>
  <summary>引导词、词汇表、下一课</summary>
  <p>引导词是 <code>wait</code>，点名听的人。没有 <code>GLOSSARY.md</code> 仍可重讲，只是少了项目名词那一半。</p>
  <p>可连用两次。若第二次变成干巴省略，说明页认为它走歪了。</p>
  <p>下一课是 <code>writing-for-agents</code>。Productivity 栏里 wait-what 的下一项是它。prototype 和 research 在目录里更靠前，本课不把游标退回到那里。</p>
</details>

## 示例
{: #example}

贯穿场景仍是前几课那台 ESP32 充电桩固件。你懂 OCPP 1.6。你不懂这些技能。上一课的模拟停在 teach：教学仓路径已在纸上，确认前不落盘、不改固件。眼下卡点不再是「要跨会话建课」。卡点是：代理刚甩出一句充满自造缩写的解释，说 BootNotification 的时间戳该怎样「对齐 CSMS epoch skew」，你已经跟丢。若你回「写短一点」，说明页认为它可能剪成更碎的句子。若其实要先建词汇表，说明页认为该用 grill-with-docs。这里已经跟丢，该用这一项。

不用 wait-what 时，你会在同一句行话上继续猜，或者让它越写越短却仍缺前提。用了它、却把它当成「强制缩写」，说明页认为机制点错了。用了它、却在其实要学新课的时候调用，说明页认为该用 teach。这就是这一课要你先看见的地方。

环境和前提：技能按作者的安装说明装好。本示例不要求你现在安装，也不要求你现在调用。你在读这一课，不在桩上操作，也不在写真实的仓库文件。下面全部是模拟，不是在你的机器上、也不是在 WSL 里实测过的记录。

在哪里操作：若以后调用，是 Claude Code 的对话输入框，工作目录仍是当前联调对话。怎么调用：输入斜杠 `/wait-what`。说明页没有给出 Codex 选择器里要点哪一项，所以这里不演示点选。

本课不要现在真的送出这段。说明页写，真的调用会让代理重讲刚才那句。下面先给你将要粘贴的字，再给你一段模拟的重讲，然后停。

将要粘贴的输入：

<pre class="echo"><code>/wait-what
I lost you at "CSMS epoch skew" for BootNotification.
Re-pitch that. Use plain English. Prefer terms from
GLOSSARY.md if we have timestamp unit words. Do not
edit firmware. Do not flash the charger. Stop after
the re-pitch.</code></pre>

最后几句是这一课加上的停。说明页自己的门就是「你输入 `/wait-what` 才重讲；补前提；用明白的话」；「先别改固件、先别刷桩」是你的约束，用来把停点放在它碰产品和设备之前。模拟里，它若按说明页的「重讲并补前提」来开口，会像下面这样，然后就该停，而不是改固件仓。

模拟回显，不是实测：

<pre class="echo"><code>Re-pitch:
I meant the charger and the central system may disagree
on what the timestamp numbers mean: seconds or
milliseconds. Before we compare fields, we name the
unit in GLOSSARY.md. I did not edit firmware.</code></pre>

<p class="stop">停在调用之前，也停在任何固件仓写入、刷写和接触器操作之前。本课的过关不输入这条斜杠去真的运行，也不代写产品代码。若你以后在自己的对话里真的调用，先看它交回的是补了前提的重讲，还是只删字的碎片、或已经改到固件仓；重讲放在你面前，就停。要建跨会话课程，是上一课的事。要先把词写进词汇表，是 grill-with-docs 的事。写固件、刷桩、改继电器，仍不是这一课的输出。</p>

会看到什么：这一课若保持模拟，你只在纸上或对话草稿里看到一段重讲。固件仓没有新文件。你不会在这一课里看到 teach 的 HTML 课，也不会看到写作给代理读的新技能稿。

你在纸上就能做出的最小产物是四行，不必运行技能。卡点：上一句没听懂，不是要更短的省略。动作：`/wait-what`。门：补前提；明白的话；尽量用词汇表。停点：确认前不改固件、不刷桩。这是演示用的草稿，不是已经落盘的重讲。

常见出错：你真的送出了这段，它只删字，不补前提。说明页写这时走歪了。另一个常见出错，是其实要学新课，却调用了它。那是上一课。再一个出错，是行话还没出现，却用它代替 grill-with-docs。还有一个出错，是把示例当成已在你的 WSL 实测。

自检：看固件仓有没有被这次阅读写入，看对话里有没有开始代刷桩。这一课若保持模拟，两处都应该没有。复述里仍停在「跟丢了才用；点名听的人；补前提；不要只剪字」上。

过关标准：你能复述「它让代理重讲没落地的那句；点名的是你的状态；和写短一点、teach、grill-with-docs 差在哪；不要在跟丢时只回写短一点」。纸上有一张卡点、一个 `/wait-what`、一个停在「确认前不改固件」的句子。仓库里没有被这次阅读改动的产品文件。你还没有给桩上电，也没有刷写。
