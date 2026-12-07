---
layout: post
title: 第13课：先出加深候选，再问你挑哪一张
date: 2026-12-08 08:03:00 +0800
category: matt
tags:
  - Matt 技能课
---

improve-codebase-architecture 去仓库里找可以加深的浅模块：接口几乎和实现一样宽的地方。它写成一份临时目录里的 HTML 报告，再就你挑的那一张开追问。整次运行不改产品代码。你自己输入 `/improve-codebase-architecture`；代理不会自己伸手来拿。这一课停在调用之前。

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

这一课讲 Matt Pocock 的技能 `improve-codebase-architecture`。官方说明页是 <https://www.aihero.dev/skills-improve-codebase-architecture>。官方技能文件是 <https://github.com/mattpocock/skills/blob/main/skills/engineering/improve-codebase-architecture/SKILL.md>。报告版式另见同目录的 `HTML-REPORT.md`。仓库说明是 <https://github.com/mattpocock/skills/blob/main/README.md>。本课是本站的第 13 课。上一课是 codebase-design。说明页把它写成周期性维护：找出值得加深的模块，再用上一课的词来设计。本课只讲 `/improve-codebase-architecture`。

未获准全文转载。每个来源只摘不超过 25 个英文词，其余用我的话说明。

说明页的短摘：

> It never changes the code. The whole run produces a conversation and one HTML file

技能文件的两处短摘，不是连在一起的原文：

> Surface architectural friction and propose deepening opportunities

> Do NOT propose interfaces yet. After the file is written, ask

官方顺序我按说明页上印出的位置核对，不按发布时间。说明页的 Where it fits 写：它是周期性维护，隔几天跑一次，用来排队工作，不是主链上的一步。邻居是 codebase-design（深度和缝的词）、grilling（你选定候选之后走决策树）、domain-modeling（决定成形时更新 `GLOSSARY.md` 和 ADR）。输出是一个想法，回到主链时进 grill-with-docs 或 to-spec。主链末端的对照项是 retro：这一项改善代理工作于其中的代码，retro 改善构建之后的环境。拿不准用哪一项时，ask-matt 负责指路。易混的三项里，已经单讲过的是 codebase-design 和 wayfinder；另一项尚未单讲、并且会把「没有好缝可锁住这个 bug」送回这里的，是 diagnosing-bugs。总览页推荐名单有 `/tdd`、`/triage`，名单里没有 improve-codebase-architecture。总览和说明页不一致时，跟说明页。下一课因此进入尚未单讲的 `diagnosing-bugs`，说明页在 <https://www.aihero.dev/skills-diagnosing-bugs>。

说明页写：你自己输入 `/improve-codebase-architecture`。它用在四处：隔几天例行维护；大构建前对着规格问「怎样让这次改动变容易」；对无结构或 vibe-coded 仓库做棕地审计；写测试之前先找缺失的缝。两个过滤器挡住泛泛的清理建议：每张候选必须通过删除测试——删掉这块，复杂度是收到更小接口后面，还是散回各个调用者，只有前一种进报告；除非你点名区域，否则先看近期提交，盯经常改的路径。没人碰的加深，是永远回不了本的重构。

说明页写，报告落到操作系统临时目录，不进仓库。有 `GLOSSARY.md` 或 `docs/adr/` 就先读，让候选写成领域里的名词。追问循环里可以增补词汇表；拒绝某张候选若有持久理由，可记成 ADR，免得下次再提。徽章分 `Strong`、`Worth exploring`、`Speculative`。报告末尾有 Top recommendation，然后停下问你挑哪一张。选中之后才开 grilling：约束、缝后面放什么、哪些测试留下、加深后的接口该什么样。那一轮的产出是决定，不是 diff。

## 中文翻译与讲解
{: #explain}

先译短摘。说明页那句的意思是：它从不改代码。整次运行只产出一场对话，和一份 HTML 文件。技能文件那句的意思是：把架构上的摩擦揭出来，并提出加深机会。文件写好之后，先不要提议接口；问用户想探索哪一张。

作者的说法是：浅模块是接口几乎和实现一样宽；深模块是大量行为藏在小而稳的接口后面。报告找三种浅：只为可测抽出去的纯函数，真毛病却在调用方式上（没有局部性）；跨缝泄漏的模块；不打开五个文件就弄不懂的概念。每张卡写文件、摩擦、白话方案、局部性与杠杆上的收益、前后对照图、强度徽章。我的理解：把它当成「先列出值得加深的候选并停住」，不要当成「让代理在这一轮里直接重构仓库」。

不用它，会卡在这里：桩上「从 StartTransaction 到接触器」那一块，有人觉得该拆，有人觉得先别动。没有删除测试，也没有看最近改过哪些路径，代理会给出一串泛泛的清理建议，或者直接改文件。上一课只给词；这一课负责找出「哪一块值得用那些词」。

按说明页合在一起的用法，做这五步。这五步是人怎样开车。说明页写它自己会出报告、再问你：

1. 确认你要的是调查，不是当场重构。已经选定模块、只要词，用上一课 codebase-design。问题大到一张图装不下，用 wayfinder。某个具体缺陷要锁住，先看 diagnosing-bugs；若发现没有好缝，再回到这一项。
2. 你自己输入 `/improve-codebase-architecture`。大构建前，把规格指给它，并问怎样让这次改动变容易。例行维护可以不带方向。
3. 等它写出临时目录里的 HTML 报告，并停下来问你挑哪一张。不要在报告出来之前让它改产品代码。
4. 只挑一张。说明页写：一张候选开一轮；多张塞进同一对话，上下文会被报告、追问、词汇表和改动一起塞满。把其余写成以后可捡的票。
5. 追问得到的是决定，再进 to-spec 或 grill-with-docs。本课示例不停在真的调用，也不进入追问后的改仓库。

术语。deepening opportunity，加深机会，是浅模块变成深模块的候选。deletion test，删除测试：删掉这块，复杂度是集中到更小接口后，还是散回调用者；只有前者进卡。strength badge，强度徽章：`Strong` 是删除测试过关且摩擦真实；`Worth exploring` 说得通，但收益取决于代码下一步往哪走；`Speculative` 多为凑完整，多数可忽略。locality / leverage，局部性 / 杠杆：上一课的词，报告必须用它们说明收益，不能只写「更干净」。这些是我用普通话给说明页和技能文件里的词做的定义。

容易混淆的一点：这一项和 codebase-design。上一课是词；这一课是找模块。找到之后，再用上一课的词设计。另一处：和 diagnosing-bugs。后者针对已经能叫出名字的缺陷；没有好缝可锁时，才回到这里开调查。再一处：和 wayfinder。后者是跨多会话的大地图；这一项是隔几天排队的加深候选。说明页还写：它很少会说「仓库挺好」；要用徽章自己校正——若全是 `Speculative`，等于没找到。

什么时候不用。第一，你已经选好模块，只差把词说准。用 codebase-design。第二，你要的是对一个已知症状的诊断环。用 diagnosing-bugs。第三，你要马上改代码。说明页写整次运行不改代码；实现走后来的 to-spec → to-tickets → implement。第四，你在 Codex 或其他没有 Claude Code `Agent`/`Explore` 工具的环境里，指望同样深度的并行扫描。说明页写：探索步骤点名了那个工具；没有它仍能跑，但扫描没那么彻底。第五，你只想听「没什么问题」。说明页写它几乎不会这样说。

客户端的写法要分开。Claude Code 用斜杠，官方说明页写的调用就是输入 `/improve-codebase-architecture`。技能文件文首有 `disable-model-invocation: true`，和说明页「代理不会自己伸手」一致。仓库 README 把这一项放在要人自己输入的那一列。README 里，Claude Code 的安装行是 `claude plugin install mattpocock-skills@claude-plugins-official`，Codex 是先 `codex plugin marketplace add mattpocock/skills`，再 `codex plugin add mattpocock-skills@mattpocock`。总览页另有 `npx skills@latest add mattpocock/skills`。说明页没有另外写出一套 Codex 选择器的点选步骤。所以下面的示例只演示已经写明的斜杠。这些安装行来自今天看到的 README 和总览页，不是本课要你现在去执行的步骤。

<details>
  <summary>报告坏掉、追问过长、下一课</summary>
  <p>报告用 CDN 加载 Tailwind 和 Mermaid。没有网络，或安全钩要求的 SRI 哈希和 CDN 实际字节对不上，页面会变成无样式的生 HTML。变通办法是要求内联 CSS 和手画 SVG。这是仍开着的问题。</p>
  <p>追问过长：说明页写最常见的抱怨是模型跳过「先报告、再让你挑」，直接就第一个想法问几十上百个问题。可以说「don't grill me, just show the report」。设计意图是报告在前，追问只对你选中的那张；较弱模型会跳过。这是仍开着的问题，也还没有文档化的无追问模式。</p>
  <p>下一课进入 <code>diagnosing-bugs</code>。说明页把它写成易混邻居：有具体缺陷时用它；没有好缝可锁时，再回到这一项。总览页的推荐短名单不作为下一课的顺序。</p>
</details>

## 示例
{: #example}

贯穿场景仍是前几课那台 ESP32 充电桩固件。你懂 OCPP 1.6。你不懂这些技能。上一课的模拟停在 codebase-design 只给词：把 ChargeTransaction 变成接触器命令的那一块，接口要说出允许吸合的条件、错误和与 StatusNotification 的先后；当时只有真接触器，第二件适配器还没有名字。眼下卡点不再是词。卡点是：仓库里还有别的浅模块，你不知道先加深哪一块；若直接说「把架构改好」，代理可能开改固件。

不用 improve-codebase-architecture 时，你会让它「把充电桩固件结构理一理」，它可能直接拆文件。用了它、却在报告出来之前说「顺手改掉」，说明页认为它越界了：整次运行不该改代码。用了它、却在同一对话里连挑三张并追问到底，说明页认为上下文会被塞满。这就是这一课要你先看见的地方。

环境和前提：技能按作者的安装说明装好。本示例不要求你现在安装，也不要求你现在调用。你在读这一课，不在桩上操作。下面全部是模拟，不是在你的机器上、也不是在 WSL 里实测过的记录。

在哪里操作：若以后调用，是 Claude Code 的对话输入框。怎么调用：输入斜杠 `/improve-codebase-architecture`，然后把下面这段粘贴进去。Codex 的官方安装命令见上一节；本页没有给出选择器里要点哪一项，所以这里不演示点选。

本课不要现在真的送出这段。说明页写，真的调用会读仓库、写临时 HTML，并在追问里可能改 `GLOSSARY.md`。下面先给你将要粘贴的字，再给你一段模拟的开口，然后停。

将要粘贴的输入：

<pre class="echo"><code>Survey this ESP32 OCPP 1.6 charger firmware
for deepening opportunities only.
Prefer paths that change often around
StartTransaction and the contactor.
Write the HTML report to the OS temp dir.
Do not edit firmware.
Do not open a grilling loop yet.
Stop after the report and ask which card.</code></pre>

最后几句是这一课加上的停。说明页自己的步骤是出报告再问你挑哪一张；「别改固件、先别开追问」是你的约束，用来把停点放在它动手改产品代码之前。模拟里，它若按说明页的「调查、不重构」来开口，会像下面这样，然后就该停，而不是改仓库。

模拟回显，不是实测：

<pre class="echo"><code>Report only. Temp file:
/tmp/architecture-review-charger.html
Candidate Strong: contactor command module.
Deletion test: callers would re-grow close rules.
Candidate Worth exploring: StatusNotification
timing helpers extracted only for tests.
No firmware edited. No grill started.
Which card do you want to explore?</code></pre>

<p class="stop">停在调用之前，也停在任何固件编辑之前。本课的过关不输入这条斜杠去真的运行，不打开临时 HTML 以外的产品文件来改，不进入追问后的 to-spec，不编译，不给充电桩刷写，也不让接触器吸合。若你以后在自己的对话里真的调用，先看它是在出报告并提问，还是已经开始改固件；报告出来、问你挑哪一张，就停。要它去锁一个已知缺陷，是下一课 diagnosing-bugs 的事。写固件、刷桩、改继电器，仍不是这一课的输出。</p>

会看到什么：这一课若保持模拟，你只在纸上或对话草稿里看到报告路径和两张候选。仓库里没有新的重构。它不会去实现第二件接触器适配器。你不会在这一课里看到 to-tickets。diagnosing-bugs 是下一课的事。

你在纸上就能做出的最小产物是四行，不必运行技能。范围：只看 StartTransaction 到接触器附近、最近常改的路径。删除测试：若删掉接触器命令那一块，每个调用者都要自己长出吸合规则，它才进 Strong。产物：一份临时 HTML，不是仓库里的重构。停点：问「哪一张」之前，不改固件。这是演示用的草稿，不是已经写进仓库的报告。

常见出错：你真的送出了这段，它开始改源文件。先看工作区有没有产品文件变动。有，就还没停在「只出报告」。另一个常见出错，是报告全是 Speculative，你却当成必须做完的重构清单。说明页写：全是 Speculative，等于没找到。再一个出错，是同一对话连做三张候选。说明页要一张一轮。还有一个出错，是问题其实是一个已能叫出的缺陷，却用这一项去泛泛扫描。那是下一课。

自检：看有没有被改过的固件文件，看对话里有没有在你点名之前就开始追问第一张卡。这一课若保持模拟，两处都应该没有。复述里仍停在报告和提问上，并且写明还没有提议接口实现。

过关标准：你能复述「它调查加深机会，写临时 HTML，不改代码；删除测试不过的不进卡；你自己输入斜杠；挑一张再追问；产出是决定，不是 diff」。纸上有一个范围、一句删除测试、一个停在「问哪一张」的句子。仓库里没有被这次阅读改动的产品文件。你还没有给桩上电，也没有刷写。
