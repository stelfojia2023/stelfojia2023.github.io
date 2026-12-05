---
layout: post
title: 第11课：词冲突了就停，当场写进词汇表
date: 2026-12-06 08:03:00 +0800
category: matt
tags:
  - Matt 技能课
---

domain-modeling 在你改领域模型时打断你：词和词汇表冲突就问，含糊就逼你定一个规范词，关系要用具体情景试过。词一旦定下，当场写进 `GLOSSARY.md`，不留到会话末尾再汇总。决定另有三道门槛，过不了就不写 ADR。你自己输入 `/domain-modeling`，或在别的技能说要加载它时点名。这一课停在调用之前。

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

这一课讲 Matt Pocock 的技能 `domain-modeling`。官方说明页是 <https://www.aihero.dev/skills-domain-modeling>。官方技能文件是 <https://github.com/mattpocock/skills/blob/main/skills/engineering/domain-modeling/SKILL.md>。词汇表格式是 <https://github.com/mattpocock/skills/blob/main/skills/engineering/domain-modeling/GLOSSARY-FORMAT.md>。决定记录格式是 <https://github.com/mattpocock/skills/blob/main/skills/engineering/domain-modeling/ADR-FORMAT.md>。仓库说明是 <https://github.com/mattpocock/skills/blob/main/README.md>。本课是本站的第 11 课。上一课是 wayfinder。说明页把它写成模型被改时才上场的主动纪律：任何技能都可以读 `GLOSSARY.md` 来借用词；这一项是在你改变模型时打断你。`grill-with-docs` 与 `wayfinder` 已讲过。本课只讲 `/domain-modeling`。

未获准全文转载。每个来源只摘不超过 25 个英文词，其余用我的话说明。

说明页的短摘：

> It is the active discipline, not the passive one.

技能文件的短摘：

> Don't batch these up: capture them as they happen.

官方顺序我按说明页上印出的位置核对，不按发布时间。说明页写：它多半在别的技能底下被模型调用，也能单独调用。grill-with-docs 在追问时驱动它，wayfinder 画地图时加载它，triage 用它让票保持项目自己的词，improve-codebase-architecture 在决定落下时调用它。最近的同伴是 codebase-design：一个管领域里的词，一个管模块的形状。总览页推荐名单里有 `/domain-model`、`/tdd`、`/triage`，和这篇说明页不是同一张表。总览和说明页不一致时，跟说明页。下一课因此进入尚未单讲的 `codebase-design`，说明页在 <https://www.aihero.dev/skills-codebase-design>。仓库 README 里，模型可调用的工程技能也把 codebase-design 排在 domain-modeling 后面。这和说明页的同伴关系一致，不跟总览页那张短名单。

说明页写：自动调用是这一项最弱的地方。grill-with-docs 或 wayfinder 说要加载它时，模型常常只加载 grilling，把它漏掉。一场追问结束而 `GLOSSARY.md` 没变，通常就是漏了。要和另一项一起，就点名调用它。词汇表和 ADR 的门槛不同。词汇表在含糊的词变成规范词时写下。ADR 要三件同时成立才提供：难逆、没有上下文会让人吃惊、真有取舍。缺一件就不写。说明页写，最常被报告的问题是模型把「写进词汇表」当成可以记下每一句回答，文件变成一份进行中的规格。

## 中文翻译与讲解
{: #explain}

先译短摘。说明页那句的意思是：它是主动的纪律，不是被动的那一种。技能文件那句的意思是：不要攒到一起再写，词定下来的当时就记。

作者的说法是：词就是问题时才用它。两个人说的 cancellation 不是一回事，就定一个规范词，把其余的放进 `_Avoid_`。Account 在三个文件里干三件事，就把它拆开。你刚做了一个难逆的结构选择，它才提供一份 ADR，而且要过那三道门槛。模块的缝在哪里、接口有多深，那是 codebase-design，不是这一项。你只想查一个词，不要调用它，去读 `GLOSSARY.md` 这个文件。我的理解：把它当成「改模型时的当场记录」，不要当成「会话结束时补一份好看的名词表」，也不要当成「让代理替你发明你自己还不懂的词」。

不用它，会卡在这里：你和代理都在说「会话」，桩侧状态机说的是一次充电事务，中央系统说的是一笔结算，日志说的是一串采样。三件事共用一个字，规格写完才发现对不上。或者你等到最后才导出一份词汇表，中间已经用错词改了文件。说明页写：结束时才写的词汇表是会话的摘要；中间写下去的那一版，才是会话的产物。

按说明页合在一起的用法，做这六步：

1. 确认问题在词上：同一个词有两义，或一个词干三件事。若问题是模块的形状，改去 codebase-design。若你只是要查已有定义，打开文件读，不要启动这一项。
2. 你自己输入 `/domain-modeling`。若是在 grill-with-docs 或 wayfinder 里，说明页要你点名把它一起加载。只靠模型自己想起来，是说明页写明的弱处。
3. 它对照已有词汇表挑战你的用词，或给含糊的词提一个规范说法。你回答哪一个才是你的意思。它不替你挑一个就往下走。
4. 用一个具体情景试关系的边界。情景要能逼你说出两件事在哪里分开。
5. 你若说「代码就是这样工作的」，它去对代码。代码和你刚才那句不一致，就当面指出，在改词或改代码之前先说清哪边对。它不对议题跟踪器做检索。几个月前在已关闭的议题里吵完的命名，它会当成新问题再问。说明页写，眼前的办法是把那条决定写进仓库自己的 `docs/agents/domain.md`。
6. 词定下来的当时，按格式写进 `GLOSSARY.md`：一两句说它是什么，放弃的同义词放在 `_Avoid_`。ADR 只在三道门槛都过时才提供，不过就说出缺哪一道。然后停。本课示例不停在真的写文件。

术语。ubiquitous language，这里按说明页的用法，指这一项目里大家和代理共用的那一套词；旧的单独技能 `/ubiquitous-language` 已经去掉，工作并进这一项，不是改名后的弃用期。bounded context，是边界清楚的一块领域，多数仓库只有一块，所以根目录一份 `GLOSSARY.md` 就够。GLOSSARY-MAP，是同一词在两块领域里意思都对、但不相同的时候，才在根目录用来指向各自的词汇表。ADR，是 architecture decision record，一份决定的记录：上下文、选择、理由，通常一到三句。`_Avoid_`，是你放弃的那些叫法，不是第二种都算对的别名。这些是我用普通话给说明页和格式文件里的词做的定义。

容易混淆的一点：domain-modeling 和 grill-with-docs。说明页写，grill-with-docs 在追问时驱动这一项；你若只想要纪律、不想走那一套追问步骤，就直接调用 domain-modeling。另一处容易混的是词汇表和 ADR。词定了就写词汇表。决定要三道都过才配一份 ADR，而且是提供，不是假定你已经要写。再一处：读 `GLOSSARY.md` 不是这一项。任何技能都可以读。这一项是你正在改模型。

什么时候不用。第一，一天就能做完的小改。说明页写，这种时候可以跳过词汇表。第二，你还不知道自己要哪个词。说明页写，它不替你发明你并不理解的词；相关的陷阱是名词用对了、概念仍是错的，读起来像对的。第三，文件已经膨胀到塞满实现细节。先用说明页写的那条去让 grill-with-docs 把词汇表收短、去掉实现细节；瘦下来而且确实跨了两块领域，再拆 `GLOSSARY-MAP.md`。把膨胀的文件拆开，只得到好几份膨胀的文件。第四，问题是模块的缝和深浅。用 codebase-design。第五，你的团队已有自己的 ADR 格式。说明页写，今天不能干净地只留词汇表、换掉 ADR 那一半；可以本地复制技能再改，或在仓库自己的代理文档里覆盖 ADR 约定。这是未完成的请求，不是本课要你现在去改技能。

客户端的写法要分开。Claude Code 用斜杠，官方说明页写的调用就是输入 `/domain-modeling`。仓库 README 里，Claude Code 的安装行是 `claude plugin install mattpocock-skills@claude-plugins-official`，Codex 是先 `codex plugin marketplace add mattpocock/skills`，再 `codex plugin add mattpocock-skills@mattpocock`。技能总览页上的安装行和 README 不是同一句。总览页写的是 `npx skills@latest add mattpocock/skills`，以及 `claude plugins install mattpocock-skills`。说明页没有另外写出一套 Codex 选择器的点选步骤。所以下面的示例只演示已经写明的斜杠，不把某种我没有在这页上看到的选择器说法，写成官方命令。这些安装行来自今天看到的 README 和总览页，不是本课要你现在去执行的步骤。

<details>
  <summary>两份文件的门槛、膨胀、下一课</summary>
  <p>词汇表只放本项目的词。定义一两句，说它是什么，不说它怎样实现。一般的编程概念，即使项目里用得很多，也不写进去。别的词在定义里出现时用粗体，让句子说明两者的关系。</p>
  <p>ADR 放在 <code>docs/adr/</code>，编号顺延，例如 <code>0001-slug.md</code>。正文可以只有一段。代码仍是「做了什么」的依据；ADR 补的是「为什么」。决定变了，就写一份新的，把旧办法放进考虑过的选项，删掉旧文件。Git 还留着。三道门槛缺任何一道，连提供都不必。</p>
  <p>说明页写，未经复查、由代理写出来的词汇表比没有更糟：后面的会话会把里面自信的句子当成真的。文件变短的次数，应当和变长一样常见。</p>
  <p>下一课进入 <code>codebase-design</code>。说明页写它是这一项最近的同伴：词是领域的，形状是模块的。总览页的推荐短名单不作为下一课的顺序。</p>
</details>

## 示例
{: #example}

贯穿场景仍是前几课那台 ESP32 充电桩固件。你懂 OCPP 1.6。你不懂这些技能。上一课的模拟停在 wayfinder 只画决策地图、不写产品代码。眼下地图里有一张票，问的是「接触器吸合之后，哪一件事算结束」。卡点不是缺一张地图。卡点是：同一个「事务」在桩的 StartTransaction、在运营商的结算单、在电表采样里各指一件事。若不先把词定下来，代理会挑一个意思写进状态机。

不用 domain-modeling 时，你会让它「按上下文理解事务」，文件里三个意思都还在。用了它、却把采样间隔、错误码和函数名都写进 `GLOSSARY.md`，说明页认为词汇表被当成了规格。用了它、却因为「我们决定打印一条日志」就写 ADR，说明页认为三道门槛没过。这就是这一课要你先看见的地方。

环境和前提：技能按作者的安装说明装好。本示例不要求你现在安装，也不要求你现在调用。仓库里可以还没有 `GLOSSARY.md`。说明页写，第一词定下来时才懒创建，不提前造空文件。你在读这一课，不在桩上操作。下面全部是模拟，不是在你的机器上、也不是在 WSL 里实测过的记录。

在哪里操作：若以后调用，是 Claude Code 的对话输入框。怎么调用：输入斜杠 `/domain-modeling`，然后把下面这段粘贴进去。Codex 的官方安装命令见上一节；本页没有给出选择器里要点哪一项，所以这里不演示点选。

本课不要现在真的送出这段。说明页会在词定下来时改 `GLOSSARY.md`。真的调用可能创建或改写仓库里的文件。下面先给你将要粘贴的字，再给你一段模拟的开口，然后停。

将要粘贴的输入：

<pre class="echo"><code>The word "transaction" is doing three jobs
in this ESP32 charger:
OCPP 1.6 StartTransaction to StopTransaction,
the operator's settlement record,
and the meter-value sample series.
Challenge the word. Propose one canonical term.
Do not write the glossary file yet.
Do not write an ADR.
Do not edit firmware.
Ask which meaning I intend, then stop.</code></pre>

最后几句是这一课加上的停。说明页自己的步骤是词定下来就当场写；「先别写文件、先别写 ADR、先别改固件」是你的约束，用来把停点放在它提问之前。模拟里，它若按说明页的「停下来问你指的是哪一个，而不是自己挑一个」来开口，会像下面这样，然后就该停在等你回答，而不是改仓库。

模拟回显，不是实测：

<pre class="echo"><code>Domain term conflict, no file written.
"transaction" is three jobs, not one term.
I will not pick one for you.
Which do you mean: the OCPP exchange,
the settlement record, or the meter series?
No ADR: naming this is not yet a hard-to-reverse trade-off.
Waiting before GLOSSARY.md or firmware.</code></pre>

<p class="stop">停在调用之前，也停在任何词汇表写入之前。本课的过关不输入这条斜杠去真的运行，不创建 <code>GLOSSARY.md</code>，不创建 <code>docs/adr/</code>，不修改源文件，不编译，不给充电桩刷写，也不让接触器吸合。若你以后在自己的对话里真的调用，先确认它问的是哪一个词，而不是自己选了就改状态机；词是你定的，才允许它按格式写下，并带上 <code>_Avoid_</code>；ADR 要它说出三道门槛里缺了哪一道，或缺的那一道其实已过。写固件、刷桩、改继电器，仍不是这一课的输出。</p>

会看到什么：这一课若保持模拟，你只在纸上或对话草稿里看到那段复述。仓库里没有新的 `GLOSSARY.md`，也没有新的 ADR。它不会去实现 StatusNotification。你不会在这一课里看到它真的合并一张功能 PR。codebase-design 是下一课的事。

你在纸上就能做出的最小产物是两行，不必运行技能。规范词先写成：ChargeTransaction，指 OCPP 1.6 里从 StartTransaction 到 StopTransaction 的那一次交换。`_Avoid_`：结算单、采样序列。再写一句拒绝 ADR 的理由：只是给三个旧叫法里的一个起了规范名，明天改名代价不大，所以「难逆」这一道没有过。这是演示用的草稿，不是已经写进仓库的文件。

常见出错：你真的送出了这段，它直接改了固件或写了一长份带实现细节的词汇表。先看工作区有没有 `GLOSSARY.md` 或产品文件变动。有，就还没停在「先问」。另一个常见出错，是把 `_Avoid_` 里的词也当成都能用的别名。说明页要的是放弃它们。再一个出错，是一场追问结束、词汇表完全没变，却以为 domain-modeling 已经在场。说明页把这写成漏加载。还有一个出错，是问题其实在模块的缝上，却用这一项去辩论接口深浅。

自检：看有没有新的 `GLOSSARY.md`，看有没有新的 ADR 文件。这一课若保持模拟，两处都应该没有。复述里仍在问你指的是三个意思里的哪一个，并且写明还没有写文件。

过关标准：你能复述「改模型时才用；读词汇表不是这一项；词当场写下，不攒到最后；ADR 要难逆、会让人吃惊、真有取舍，缺一就不写；自动调用常常会漏，要自己点名」。纸上有一个规范词和一行 `_Avoid_`，以及一句说清哪道 ADR 门槛没过的话。仓库里没有被这次阅读改动的词汇表或产品文件。你还没有给桩上电，也没有刷写。
