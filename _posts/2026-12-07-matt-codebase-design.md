---
layout: post
title: 第12课：它只给词，不替你开一轮设计
date: 2026-12-07 08:03:00 +0800
category: matt
tags:
  - Matt 技能课
---

codebase-design 把设计一个模块时用的词定死：模块、接口、深度、缝、适配器、杠杆、局部性。它禁止用组件、服务、API、边界去替换。它是一份参照，不是一道工序：不跑循环，不产生文件，也不停下来问你。你若只对它说「往下做」，代理会自己发明一道工序。你自己输入 `/codebase-design`，或在别的技能需要这套词时用到它。这一课停在调用之前。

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

这一课讲 Matt Pocock 的技能 `codebase-design`。官方说明页是 <https://www.aihero.dev/skills-codebase-design>。官方技能文件是 <https://github.com/mattpocock/skills/blob/main/skills/engineering/codebase-design/SKILL.md>。加深一份依赖关系时读的文件是 <https://github.com/mattpocock/skills/blob/main/skills/engineering/codebase-design/DEEPENING.md>。把同一模块的接口做多稿再比较的文件是 <https://github.com/mattpocock/skills/blob/main/skills/engineering/codebase-design/DESIGN-IT-TWICE.md>。仓库说明是 <https://github.com/mattpocock/skills/blob/main/README.md>。本课是本站的第 12 课。上一课是 domain-modeling。说明页把它写成随时可以取用的一层词：领域里的词归 domain-modeling，模块的形状归这一项。本课只讲 `/codebase-design`。

未获准全文转载。每个来源只摘不超过 25 个英文词，其余用我的话说明。

说明页的短摘：

> It is a reference, not a process. It runs no loop, produces no artifact, and never stops to ask you a question.

技能文件的两处短摘，不是连在一起的原文：

> don't substitute "component," "service," "API," or "boundary."

> One adapter means a hypothetical seam.

官方顺序我按说明页上印出的位置核对，不按发布时间。说明页的 Where it fits 写：它不是任何一条链上的一步，而是工程技能底下的词汇层。最近的同伴是 domain-modeling，那个已经在第 11 课单讲过。另一项是 improve-codebase-architecture：它去仓库里找可以加深的候选，并用这一套词写下来；找到模块之后，再用这一课的词来设计。拿不准该用哪一项时，ask-matt 负责指路，那一课已经讲过。总览页的推荐短名单是 `/grill-me`、`/grill-with-docs`、`/domain-model`、`/to-prd`、`/to-issues`、`/tdd`、`/triage`。名单里的 `/domain-model` 和说明页的 domain-modeling 不是同一个写法，名单里也没有 improve-codebase-architecture。总览和说明页不一致时，跟说明页。下一课因此进入尚未单讲的 `improve-codebase-architecture`，说明页在 <https://www.aihero.dev/skills-improve-codebase-architecture>。仓库 README 把这一项放在模型可以自己调用的工程技能里，紧挨在 domain-modeling 后面；improve-codebase-architecture 则在要人自己输入的那一列。这和说明页「一个是词，一个是去找候选」的分法一致，不跟总览页那张短名单。

说明页写：你已经知道要改哪一块代码、需要想它的形状时，才用它。形状是指缝放在哪、接口能小到什么程度、抽出去之后调用者是不是少掉了复杂度。也可以用它来结束一场「这个设计词到底指什么」的争论。问题若是领域里的词，用 domain-modeling。还不知道改哪一块，用 improve-codebase-architecture。想让人把设计争清楚，而不只是把词安上，用 grilling。有一件具体行为要做出来，并且要测试在重构之后还在，用 tdd。

说明页写，两个附属文件不是一上来就整份读进上下文。DEEPENING.md 把候选的依赖分成四类，因为类别决定你怎样跨过那条缝去做测试。DESIGN-IT-TWICE.md 让并行的子代理给同一个模块做出三份以上彼此差很远的接口，再按深度、局部性和缝的位置来比。说明页写，那份文件点名的工具叫 Agent，那是 Claude Code 的工具名；别的运行环境未必有同名工具。这件事记在仍开着的 issue #564。所以「做多稿」这一步没有说明页的词汇本身那么容易换环境。

## 中文翻译与讲解
{: #explain}

先译短摘。说明页那句的意思是：它是一份参照，不是一道工序。它不跑循环，不产生一份成果，也从不停下来问你一个问题。技能文件那句的意思是：不要用「组件」「服务」「API」或「边界」去替换这些词。只有一个适配器的缝，还只是假设中的缝。

作者的说法是：这套词就是这项技能。每个词都对着别的词来定义，并且写明它替换掉哪个说法。深度不是实现行数除以接口行数。那个比值会奖励把实现垫长，所以这里用的是「接口上的杠杆」。你若对着一个没有工序、也没有停规则的技能说「往下做」，代理会自己发明工序。说明页把这件事记成仍开着的 issue #449：有人让它接着把还没定的设计做完，它就拣了最像工序的那一块，也就是 DESIGN-IT-TWICE 里的并行子代理，把上一场已经看过的代码又看了一遍，很久之后才问人。变通办法是去调用一个会开车的技能，把 codebase-design 只当作那一套词。我的理解：把它当成「开口之前先把形状的词说准」，不要当成「让代理替你把模块拆开并改仓库」。

不用它，会卡在这里：桩上那段「从 StartTransaction 到接触器」的代码，有人叫服务，有人叫组件，有人叫 API 边界。三句话都像在谈设计，指的却不是同一件东西。接口若只被理解成函数签名，调用者还得自己知道什么时候允许吸合、出错怎样返回、和 StatusNotification 的先后。这些没写进词里，代理会挑一个它喜欢的形状写进去。

按说明页合在一起的用法，做这四步。这四步是人怎样取用这套词。说明页写它自己不跑循环：

1. 确认你已经知道要看哪一块。若你还不知道哪一块浅，改去 improve-codebase-architecture。若问题是「事务」这个词有三个意思，那是上一课的 domain-modeling，不是这一项。
2. 你自己输入 `/codebase-design`。别的技能需要这套词时，也会用到它。只对它说「往下做」，是说明页写明会让代理发明工序的用法。
3. 用它的词把形状说完：接口里除了签名还有哪些必须知道的事实，缝放在哪，删掉这块之后复杂度是消失还是散回各个调用者，这条缝上有一个适配器还是两个。说完就停。它不提问，也不写文件。
4. 若它开始读仓库、提议重构，说明页认为它把参照误当成了会开车的技能。停。要往下争或往下做，改去说明页点名的那几项：grill-with-docs、improve-codebase-architecture 或 tdd，这一项只提供词。本课示例不停在真的调用。

术语。module，模块，是任何有接口、又有实现的东西。故意不限定大小：一个函数、一个类、一个包、或横跨几层的一片，都可以。不要把它说成单元、组件或服务。interface，接口，是调用者要正确使用它所必须知道的一切：类型签名，加上不变条件、顺序约束、出错方式、需要的配置和性能特点。不要把它说成 API，也不要只说成签名；那两个词只够到类型那一层。implementation，实现，是模块里面的那一堆代码。adapter，适配器，是在缝上满足接口的具体东西，说的是它填哪个槽。一件东西可以是小适配器、大实现，例如一个 Postgres 仓库；也可以是大适配器、小实现，例如一个放在内存里的假件。缝是话题时用适配器，否则用实现。depth，深度，是接口上的杠杆：调用者或测试每学会一单位接口，能推动多少行为。深，是很多行为藏在小接口后面。浅，是接口几乎和实现一样复杂。seam，缝，是 Michael Feathers 用的词：一个你能改变行为、却不用在那个地方本身动手改的位置。它是接口所在的地点。缝放在哪，是单独的决定，和缝后面放什么不是同一件事。不要说边界；说明页写，边界和领域建模里的 bounded context 缠在一起。leverage，杠杆，是调用者从深度得到的：每学会一单位接口，多得到的能力。一份实现在多个调用处、多份测试里反复赚回来。locality，局部性，是维护者从深度得到的：改动、毛病、知识和核对集中在一处。修一次，所有调用者都算修过。这些是我用普通话给说明页和技能文件里的词做的定义。

容易混淆的一点：codebase-design 和 domain-modeling。上一课定的是领域里的词，例如 ChargeTransaction 指哪一次交换。这一课定的是模块的形状。两套常常一起要，因为一个深模块也需要一个准的名字；可是词冲突了就停下来写词汇表，不是这一项。另一处容易混的是这一项和 improve-codebase-architecture。后者去找「哪一块值得加深」，前者是你已经选定那一块之后用来说话的词。再一处：接口和文件夹。说明页写，有人多次要把深模块做成某种目录树或桶文件，技能没有改口。深模块说的是接口怎样设计、调用必须走这道接口，跟文件怎么摆没有绑死。浅模块也可以摆成同样的目录。

什么时候不用。第一，你还不知道改哪一块。用调查那一项，不要让这份参照替你挑模块。第二，你想要的是一场把设计树问完的追问。用 grilling，或用会开车的技能，把这一项只当词。第三，你要的是让测试在重构之后还在的那一件具体行为。用 tdd。说明页写，tdd 现在会在问题是接口形状时跟着这套词走；测试本身仍归 tdd，「缝」在 tdd 里是你下测试的那条边界，模块在这条缝后面的形状归这一项。第四，你问的是 TypeScript 里怎样挡住绕过接口的导入。说明页写，这是问得最多的问题，技能不回答。issue #458 仍开着。那条讨论里给出的办法是：包成类或立即执行的函数，并接受类会变得很大；或者做成单体仓库里的一个包，并接受那套工具；或者用 dependency-cruiser 这类检查器禁止绕过接口的导入。说明页把其中的 Effect 写成最好，dependency-cruiser 写成次好。仓库 `in-progress/` 里有一个 `setup-ts-deep-modules`，只约定 `index.ts` 的摆法，说明页写它是没有文档页的测试通道技能，也不带检查规则。那不是本课要你现在去装的东西。第五，你想把自己的词，例如 connascence，加进这张表。说明页写这类提议还开着、没有并进。表小是有意的：词的用处就是大家说得一致，一个没人稳定使用的词比没有更糟。

客户端的写法要分开。Claude Code 用斜杠，官方说明页写的调用就是输入 `/codebase-design`。仓库 README 把它放在模型也可以自己拿到的那一列，所以除了你输入，代理在设计任务对得上时也会去拿。README 里，Claude Code 的安装行是 `claude plugin install mattpocock-skills@claude-plugins-official`，Codex 是先 `codex plugin marketplace add mattpocock/skills`，再 `codex plugin add mattpocock-skills@mattpocock`。技能总览页上的安装行和 README 不是同一句。总览页写的是 `npx skills@latest add mattpocock/skills`，以及 `claude plugins install mattpocock-skills`。说明页没有另外写出一套 Codex 选择器的点选步骤。所以下面的示例只演示已经写明的斜杠，不把某种我没有在这页上看到的选择器说法，写成官方命令。这些安装行来自今天看到的 README 和总览页，不是本课要你现在去执行的步骤。

<details>
  <summary>四条原则、删除测试、下一课</summary>
  <p>深度是接口的性质，不是实现的性质。一个深模块内部可以再分成小的、能替换的部分，调用者看不见。模块可以有只给自己的测试用的内部缝，对外仍是接口上的那一条缝。</p>
  <p>删除测试：想象把这个模块删掉。复杂度消失了，它就是一层透传。复杂度在多个调用者身上重新出现，它才是把真实的复杂度藏起来了。</p>
  <p>接口就是测试所穿越的那一面。调用者和测试走同一条缝。你若想测到接口的背后，模块的形状大概就不对。</p>
  <p>一个适配器意味着这条缝还是假设。两个适配器才意味着它是真的。在真有东西跨过这条缝发生变化之前，不要切开它。只有一个适配器的缝，只是多了一层间接。</p>
  <p>下一课进入 <code>improve-codebase-architecture</code>。说明页写它是这一项的另一件近邻：它负责找到要加深的模块，这一课负责那些模块用什么词来设计。总览页的推荐短名单不作为下一课的顺序。</p>
</details>

## 示例
{: #example}

贯穿场景仍是前几课那台 ESP32 充电桩固件。你懂 OCPP 1.6。你不懂这些技能。上一课的模拟停在 domain-modeling 只问「事务」指哪一个意思，不写 `GLOSSARY.md`。眼下词先按纸上的草稿：ChargeTransaction 指从 StartTransaction 到 StopTransaction 的那一次交换。卡点不再是词有三个意思。卡点是：把这次交换变成接触器吸合或断开的那一块，有人叫它充电服务，有人叫它硬件组件，有人叫它 OCPP 的 API 边界。若不先把形状的词说准，代理会挑一个说法，开始拆文件。

不用 codebase-design 时，你会让它「把接触器那一层设计得干净一点」，它可能直接改固件。用了它、却让它「把还没定的设计做完」，说明页认为它会拣起做多稿的子代理，自己发明一道工序。用了它、却只因为「方便测试」就先切一条只有真接触器、没有第二件适配器的缝，说明页认为那条缝还是假设。这就是这一课要你先看见的地方。

环境和前提：技能按作者的安装说明装好。本示例不要求你现在安装，也不要求你现在调用。你在读这一课，不在桩上操作。下面全部是模拟，不是在你的机器上、也不是在 WSL 里实测过的记录。

在哪里操作：若以后调用，是 Claude Code 的对话输入框。怎么调用：输入斜杠 `/codebase-design`，然后把下面这段粘贴进去。Codex 的官方安装命令见上一节；本页没有给出选择器里要点哪一项，所以这里不演示点选。

本课不要现在真的送出这段。说明页写，单独用这项却说「往下做」，代理可能去读代码、提议重构，或按 DESIGN-IT-TWICE 去开子代理。真的调用可能改仓库。下面先给你将要粘贴的字，再给你一段模拟的开口，然后停。

将要粘贴的输入：

<pre class="echo"><code>One module in this ESP32 charger turns an
OCPP 1.6 ChargeTransaction into contactor
commands. Name its interface, its seam,
and whether a second adapter exists.
Use the deletion test in words only.
Do not read the repo.
Do not spawn sub-agents.
Do not edit firmware.
Then stop.</code></pre>

最后几句是这一课加上的停。说明页自己的步骤是给出词然后停下；「别读仓库、别开子代理、别改固件」是你的约束，用来把停点放在它动手之前。模拟里，它若按说明页的「只给词、不开始一轮」来开口，会像下面这样，然后就该停，而不是改仓库。

模拟回显，不是实测：

<pre class="echo"><code>Vocabulary only. No files read. No sub-agents.
Module: the piece that turns one ChargeTransaction
into contactor commands.
Interface: not the function signature alone.
Caller must know when close is allowed,
which error comes back, and the order versus
StatusNotification.
Deletion test, in words: if every caller regrows
those rules, the module was hiding complexity.
Seam: only the real contactor exists, so a second
adapter is not named. One adapter, hypothetical seam.
Stopping. No refactor proposed.</code></pre>

<p class="stop">停在调用之前，也停在任何重构之前。本课的过关不输入这条斜杠去真的运行，不读取仓库来做设计，不开子代理，不修改源文件，不编译，不给充电桩刷写，也不让接触器吸合。若你以后在自己的对话里真的调用，先看它是在把词说完，还是已经开始改固件；词说完就停。要它去找「哪一块值得加深」，是下一课的事。写固件、刷桩、改继电器，仍不是这一课的输出。</p>

会看到什么：这一课若保持模拟，你只在纸上或对话草稿里看到那段复述。仓库里没有新的重构，也没有多出来的接口文件。它不会去实现 StatusNotification。你不会在这一课里看到三份并行设计稿。improve-codebase-architecture 是下一课的事。

你在纸上就能做出的最小产物是四行，不必运行技能。模块：把一次 ChargeTransaction 变成接触器命令的那一块。接口：允许吸合的条件、返回的错误、和 StatusNotification 的先后。删除测试：删掉之后，若每个调用者都要自己长出同样的吸合规则，这块是在藏复杂度。缝：现在只有真接触器，第二件适配器还没有名字，所以这条缝还是假设。这是演示用的草稿，不是已经写进仓库的设计。

常见出错：你真的送出了这段，它开始读文件并提议拆模块。先看工作区有没有产品文件变动。有，就还没停在「只给词」。另一个常见出错，是把深度说成实现行数除以接口行数。说明页写，那个比值会奖励把实现垫长。再一个出错，是只有真接触器，却说缝已经切开。说明页要的是两个适配器才算真缝。还有一个出错，是问题其实在「事务」这个词上，却用这一项去辩论领域词汇。那是上一课。

自检：看有没有被改过的固件文件，看对话里有没有子代理在做第二份、第三份接口。这一课若保持模拟，两处都应该没有。复述里仍停在词上，并且写明还没有提议重构。

过关标准：你能复述「它是参照，不是工序；不跑循环，不写文件，也不提问；对它说往下做，它会自己发明工序；深度是接口上的杠杆，不是行数比；一个适配器的缝还是假设」。纸上有一个模块、一条不只含签名的接口、一句删除测试，以及一句说清第二件适配器还没有名字的话。仓库里没有被这次阅读改动的产品文件。你还没有给桩上电，也没有刷写。
