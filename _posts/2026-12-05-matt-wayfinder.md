---
layout: post
title: 第10课：太大就先画决策地图
date: 2026-12-05 08:03:00 +0800
category: matt
tags:
  - Matt 技能课
---

wayfinder 把单会话装不下的努力，画成议题跟踪器上的决策票地图，再一张一张问到路清。它默认只做计划，不写产品代码；地图清空后交给 to-spec，不直接 implement。你自己输入 `/wayfinder`，代理不会自己去拿它。这一课停在调用之前。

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

这一课讲 Matt Pocock 的技能 `wayfinder`。官方说明页是 <https://www.aihero.dev/skills-wayfinder>。官方技能文件是 <https://github.com/mattpocock/skills/blob/main/skills/engineering/wayfinder/SKILL.md>。仓库说明是 <https://github.com/mattpocock/skills/blob/main/README.md>。本课是本站的第 10 课。上一课是 grill-me。说明页把三种 grilling 入口写成：单会话用 grill-me 或 grill-with-docs；多会话、路还不清用 wayfinder。`grill-with-docs` 与 `grill-me` 已讲过。本课只讲 `/wayfinder`。

未获准全文转载。每个来源只摘不超过 25 个英文词，其余用我的话说明。

说明页的短摘：

> It plans and does not build.

技能文件的短摘：

> Plan a huge chunk of work

官方顺序我按说明页上印出的用法核对，不按发布时间。说明页写：单会话装得下，用 grilling 更便宜；装不下且路线不清，才用 wayfinder。地图清空后接 to-spec，再 to-tickets 与 implement；不要把决策票直接当成实现票。下一课按说明页「Where it fits」里 wayfinder 调度的同伴技能，进入尚未单讲的 `domain-modeling`，说明页在 <https://www.aihero.dev/skills-domain-modeling>。总览页推荐名单与说明页不一致时，跟说明页这一课印出的表。

技能文件写：destination 先命名，再开票；地图是 index 不是 store；决策只住在票里。说明页写：你自己输入 `/wayfinder`；代理不会自己去拿它。它会顺带装上 research、prototype、grilling、domain-modeling，供票类型调度。没有配置议题跟踪器时，回退到本地 markdown；说明页不推荐把这些材料长期堆进仓库，但开源维护者常因公仓被规划票塞满而仍选本地。

## 中文翻译与讲解
{: #explain}

先译短摘。说明页那句的意思是：它做计划，不去做构建。技能文件那句的意思是：规划一大块单会话装不下的工作。

作者的说法是：你能说出目的地，却还看不见路线时，才启动它。它在议题跟踪器上建一张标了 `wayfinder:map` 的地图，子议题是决策票。每张票问一个问题，答案是决定，不是实现切片。地图有四块：Destination、Decisions so far、Not yet specified（雾）、Out of scope。frontier 是开放、未阻塞、未被领取的票；会话先把自己 assign 上去再开工。票有四类：grilling（默认真人对话）、prototype（谈话答不了的观感/行为）、research（工作区外的事实，可并行）、task（只为给决策解阻的手工步骤，不是交付目的地的一部分）。地图清空后交接，不继续写代码。我的理解：把它当成「多会话决策导航」，不要当成「让代理在地图会话里把功能做完」。

不用它，会卡在这里：你把「把桩侧遥测、固件状态机和中央系统对账一起重做」丢进单场 grill，问到上下文发糊，票还没问完代理就开始改文件。或者你跳过地图，直接 to-spec，规格写得很满，却答不上哪些决定还在雾里。说明页写：分界是会话数量，不是项目听起来有多大。

按说明页合在一起的用法，做这六步：

1. 确认努力大过一场代理会话，而且路线不清。装得下就退回 grill-me 或 grill-with-docs。
2. 确认议题跟踪器已按 setup-matt-pocock-skills 配好，并能读到「Wayfinding operations」。没有跟踪器时，它会用本地 markdown；你要更勤快地盯依赖边。
3. 开一场对话，你自己输入 `/wayfinder`。先写下 Destination：整张地图的终点，不是本场会话的终点。
4. 让它画出地图与子票。打开的票按名称呼，不要只念 `#42`。一次通常只领一张 frontier 上的票。
5. grilling 票要真人答；prototype 票去另场做扔掉的原型；research 票可并行；task 票只解阻，不写产品功能。代理若在 Notes 里写下「本图可执行」并开始改生产代码，说明页把它写成已知失败：读 Notes、把实现拆到别的会话。
6. 雾散、票清之后停。把地图交给 to-spec（`/to-spec #<map_issue>`），再 to-tickets，再 implement。本课示例不停在那些步骤。

术语。destination，是整张地图要抵达的终点。map，是带 `wayfinder:map` 标签的索引议题。fog / Not yet specified，是已知会来、却还不能精确写成问题的区域；能精确问了，就升格成票。frontier，是可领取的开放未阻塞票。decision ticket，是答案为决定的票，不是实现切片。HITL，是必须真人开口；AFK，是代理可独自推进。这些是我用普通话给说明页里的词做的定义。

容易混淆的一点：wayfinder 和 grill-with-docs。说明页写，分界是会话数：一场内能问完用 grilling；多场才用地图。另一处容易混的是决策票和实现票。地图上的票问「该不该、选哪条」；to-tickets 之后的票才切「做哪一小片可演示的实现」。再一处：task 类型不是让你在地图里写固件。说明页说这是最常被代理读错的类型。

什么时候不用。第一，一场会话问得完。用 grill-me 或 grill-with-docs。第二，决定已经做完。跳过地图，直接 to-spec。第三，你其实想现在就改代码。说明页默认 plan, don't build；地图清空后才交接。第四，你只是想压缩当前对话。那是 handoff 或 compact，不是 wayfinder。第五，努力大，但你已经能精确看见每一步实现。那也不需要先画决策雾图。

客户端的写法要分开。Claude Code 用斜杠，官方说明页写的调用就是输入 `/wayfinder`。仓库 README 里，Claude Code 的安装行是 `claude plugin install mattpocock-skills@claude-plugins-official`，Codex 是先 `codex plugin marketplace add mattpocock/skills`，再 `codex plugin add mattpocock-skills@mattpocock`。技能总览页上的安装行和 README 不是同一句。总览页写的是 `npx skills@latest add mattpocock/skills`，以及 `claude plugins install mattpocock-skills`。说明页没有另外写出一套 Codex 选择器的点选步骤。所以下面的示例只演示已经写明的斜杠，不把某种我没有在这页上看到的选择器说法，写成官方命令。这些安装行来自今天看到的 README 和总览页，不是本课要你现在去执行的步骤。

<details>
  <summary>票类型、并行、Notes 失控、下一课</summary>
  <p>grilling 默认；prototype 用于谈话答不了的观感；research 可在画图时并行；task 只为解阻。说明页写并行在纸面安全，实操仍建议一次一张；两场 grilling 会重复问你刚答过的题。</p>
  <p>最常被报告的失败：代理在 wayfinder 会话里写生产代码。约束写在地图 Notes 里，而 Notes 又由受约束的代理自己写，所以会出现「本图可执行」被后场读成许可证。缓解：读你没亲自画的图的 Notes；实现另开会话；把看起来像功能切片的 <code>wayfinder:task</code> 当打错类型。</p>
  <p>下一课进入 <code>domain-modeling</code>。说明页写 grilling 票常与它一起加载；若一场 grilling 结束而 <code>GLOSSARY.md</code> 没变，通常是漏加载了它。</p>
</details>

## 示例
{: #example}

贯穿场景仍是前几课那台 ESP32 充电桩固件。你懂 OCPP 1.6。你不懂这些技能。上一课的模拟停在 grill-me 只提问、不写文件。眼下你有一个大过单会话的目标：把「接触器吸合可信上报」做成可交接的规格，但路线穿过桩侧状态机、中央系统是否改协议、失败时操作员可见性、以及要不要动硬件信号。卡点不是某一行补丁。卡点是：若不先画决策地图，代理会把雾里的问题当成实现票，直接改固件。

不用 wayfinder 时，你会把整包丢进一场 grill 或直接 implement。用了它、却在地图会话里写 StatusNotification 实现，说明页认为破了「plan, don't build」。用了它、却把 task 票写成「实现上报模块」，说明页认为类型用错了。这就是这一课要你先看见的地方。

环境和前提：技能按作者的安装说明装好；议题跟踪器按 setup 写过 Wayfinding operations。本示例不要求你现在安装，也不要求你现在调用。你在读这一课，不在桩上操作。下面全部是模拟，不是在你的机器上、也不是在 WSL 里实测过的记录。

在哪里操作：若以后调用，是 Claude Code 的对话输入框。怎么调用：输入斜杠 `/wayfinder`，然后把下面这段粘贴进去。Codex 的官方安装命令见上一节；本页没有给出选择器里要点哪一项，所以这里不演示点选。

本课不要现在真的送出这段。说明页会开始建地图与子票；真的调用会在跟踪器或本地 markdown 留下规划议题。下面先给你将要粘贴的字，再给你一段模拟的开口，然后停。

将要粘贴的输入：

<pre class="echo"><code>Destination: a handoffable spec for trusted StatusNotification
when the contactor closes on this ESP32 charger.
Route is unclear across firmware state machine,
central-system changes, operator-visible failures,
and hardware signal assumptions.
Chart a wayfinder map of decision tickets only.
Do not write product code.
Do not edit firmware.
Do not open a pull request.
Stop after the first map draft and the first frontier list.</code></pre>

最后几句是这一课加上的停。说明页自己的步骤已经是「先画地图、票是决策」；「先别写固件、先别开 PR」是你的约束，用来把停点写清楚。模拟里，它若按说明页的「plan, don't build」来开口，会像下面这样，然后就该停在等你确认 destination 与首张 frontier 票，而不是改仓库源码。

模拟回显，不是实测：

<pre class="echo"><code>Wayfinder map draft only.
Destination recorded: handoffable StatusNotification spec.
I will create decision tickets, not implementation slices.
Frontier will list open, unblocked questions by name.
Waiting before any firmware edit or pull request.</code></pre>

<p class="stop">停在调用之前，也停在任何产品写入之前。本课的过关不输入这条斜杠去真的运行，不创建提交，不修改源文件，不在跟踪器上批量开实现票，不编译，不给充电桩刷写，也不让接触器吸合。若你以后在自己的对话里真的调用，先确认 destination 是整张地图的终点；读 Notes 里有没有「可执行」自授权；task 票若读起来像功能切片就改类型；地图清空后再交给 to-spec。写固件、刷桩、改继电器，仍不是这一课的输出。</p>

会看到什么：这一课若保持模拟，你只在纸上或对话草稿里看到那段复述。仓库产品代码没有新的改动。它不会去实现 StatusNotification。你不会在这一课里看到它真的合并一张功能 PR。domain-modeling 是下一课的事。

常见出错：你真的送出了这段，它开始改固件或把「实现上报」写进地图。先看工作区有没有产品文件变动，再看 Notes。有实现，就还没停在「只决策」。另一个常见出错，是一场会话能问完却硬上 wayfinder，说明页认为又慢又密。再一个出错，是地图清空后跳过 to-spec，直接 implement，丢掉票与票之间的链接细节。还有一个出错，是并行开两场 grilling，被重复提问耗尽。

自检：看有没有新的产品提交，看有没有功能 PR。这一课若保持模拟，两处都应该没有。复述里仍是决策票与 frontier，并且在等你确认。

过关标准：你能复述「多会话才用；先写 destination；票是决策不是实现切片；plan, don't build；清空后交 to-spec；Notes 与 task 类型要防代理偷跑」。仓库里没有被这次阅读改动的产品文件，也没有新的功能提交。你还没有给桩上电，也没有刷写。
