---
layout: post
title: 第8课：改环境，不改这一次写出的代码
date: 2026-12-03 08:03:00 +0800
category: matt
tags:
  - Matt 技能课
---

retro 回看一次编码会话，找出代理卡住的地方，并按严重程度列出候选改进。它改的是代理工作的环境，不是去修那一次写出的代码。它只提议；你选定之前，什么也不改。这一课停在调用之前。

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

这一课讲 Matt Pocock 的技能 `retro`。官方说明页是 <https://www.aihero.dev/skills-retro>。官方技能文件是 <https://github.com/mattpocock/skills/blob/main/skills/engineering/retro/SKILL.md>。仓库说明是 <https://github.com/mattpocock/skills/blob/main/README.md>。本课是本站的第 8 课。上一课是 code-review。

未获准全文转载。每个来源只摘不超过 25 个英文词，其余用我的话说明。

说明页的短摘：

> It changes the environment, not the code.

技能文件的短摘：

> Conduct a retrospective on a coding session.

官方顺序我按说明页上印出的主链核对，不按发布时间。retro 的说明页把主链写成：grill-with-docs，然后 to-spec，然后 to-tickets，然后 implement，然后 code-review，然后 retro。这和已经发出的第 2 课到第 7 课接得上。说明页写，retro 是主链最后一步。`pr` 的说明页会把自己插在 code-review 与 retro 之间；主链印出的句子没有它。总览页推荐名单与主链不一致时跟主链。implement-spec 仍是另一条路，不提前。

总览页 <https://www.aihero.dev/skills> 给主链章节的那份 markdown 地址，我今天打开仍是 404。顺序改看说明页印出的同一句。主链在本课收束。目录下一节是 Shaping。总览页把 Shaping 写成：探索一个未决问题，产出能喂回流程的决定或答案。说明页与问卷页把尚未单独成课、又属于这一节的入口写成 `/grill-me`。下一课是 grill-me，说明页在 <https://www.aihero.dev/skills-grill-me>。本课不改道，也不暂停。

仓库 README 把 retro 放在用户调用的那一组。说明页写：你自己输入 `/retro`，代理不会自己去拿它。

## 中文翻译与讲解
{: #explain}

先译短摘。说明页那句的意思是：它改的是环境，不是代码。技能文件那句的意思是：对一次编码会话做回顾。

作者的说法是：默认读当前会话的记录，或你指到会话日志里的另一次。它找出代理挣扎的时刻，给出候选修复，最严重的在前。代理写出的缺陷、找一个文件找了二十次工具调用、审查员漏掉的规则——retro 都不直接去修。它问：仓库里什么东西让这些发生，并提议下次能挡住它们的检查、指针或标准。它只提议。你选定之前，什么也不改。我的理解：把它当成「会话结束后改跑道」，不要把它当成「再开一轮去改产品代码」。

不用它，会卡在这里：上一课已经并排给出标准和规格，你却只把那一次差异修完就走。同一类找文件、漏规则、工具太贵的事，下一会话原样再来。或者你把教训写进总是加载的 `AGENTS.md` / `CLAUDE.md`，把每一会话的上下文压得更窄。说明页把那种做法推回去：机械错误应变成会失败的检查；判断题才进审查员读的标准；导航指针才留在总是加载的文件里。

按说明页和技能文件合在一起的用法，做这五步：

1. 你自己输入 `/retro`。说明页写，代理不会自己去拿它。默认审当前会话；会话已经离开「聪明区」时，清掉上下文，再把新的 `/retro` 指到日志里的上一次。
2. 它先加载 `writing-for-agents`，作为它将要提议的转向文件和技能的写法参考。然后读你点名的会话记录。
3. 按类别找候选：导航指针；自动化检查（先读仓库自己的 lint / check / CI，已有却没接上的，发现是去接，不是另起一套）；给审查员的编码标准；过大的 `AGENTS.md` / `CLAUDE.md` 里该外移的转向；工具太贵；无效的空指令；信息够不着时怎样加只读通路。仓库若完全没有护栏——没有 pre-commit，也没有跑 lint、类型检查、测试的 CI——这本身也是一条发现。
4. 写规则前先分类。机械违规变成确定性检查。只有检查器判不了的判断题，才写成 `CODING_STANDARDS.md` 里的散文。标准属于审查员，不属于实现者：实现者上下文最紧，审查员拿到的主要是差异。
5. 按严重程度把候选交给你。你选定之前，它不改文件，不装钩子，不自动接到每次会话之后。

术语。环境，是代理下次开工时会读到的检查、指针、标准与工具，不是这一次差异里的产品代码。护栏，是 pre-commit 或 CI 里真的会跑起来的那一层。导航指针，是总是加载的短文件里「去哪读」的那一行。判断题，是没有检查器能替你判的那一类。这些是我用普通话给说明页里的词做的定义。

容易混淆的一点：retro 和 code-review。说明页写，你要的是对会话产出的代码下判词，用 code-review；retro 问的是环境里什么让失误发生。另一处容易混的是它和 improve-codebase-architecture。后者只看代码结构；retro 要会话历史，改的是代理环境，不是代码本身。再一处：它不是记忆系统。它不存储「发生过什么」；它改环境，让同一类失误下次更难发生。

什么时候不用。第一，会话很顺，几乎没有可学的。说明页写，顺的会话教不出什么；有人每场都跑，多半得到没人需要的规则。第二，你要的是对差异下标准和规格的判词。用 code-review。第三，你要的是整库结构机会。用 improve-codebase-architecture。第四，你其实想让它现在就改产品代码或装上自动钩子。说明页写它只提议；曾有用户被自动钩子挡住好改动「烧伤」过，所以保持人在回路里。

客户端的写法要分开。Claude Code 用斜杠，官方说明页写的调用就是输入 `/retro`。仓库 README 里，Claude Code 的安装行是 `claude plugin install mattpocock-skills@claude-plugins-official`，Codex 是先 `codex plugin marketplace add mattpocock/skills`，再 `codex plugin add mattpocock-skills@mattpocock`。技能总览页上的安装行和 README 不是同一句。总览页写的是 `npx skills@latest add mattpocock/skills`，以及 `claude plugins install mattpocock-skills`。说明页没有另外写出一套 Codex 选择器的点选步骤。所以下面的示例只演示已经写明的斜杠，不把某种我没有在这页上看到的选择器说法，写成官方命令。这些安装行来自今天看到的 README 和总览页，不是本课要你现在去执行的步骤。

<details>
  <summary>候选会不会堆成永远加规则；通用建议从哪来</summary>
  <p>说明页承认这是它最弱的一边。它能提议删散文：转向文件里的空指令，以及该外移到标准或检查的 <code>AGENTS.md</code> / <code>CLAUDE.md</code> 行。它按这一次会话判断，所以每条删改都只是候选，不是终审。它不审计上个月它自己提议过的 lint、钩子或 CI。规则是否误伤好代码，仍要你自己剪。</p>
  <p>最强的批评是：活干完后，模型容易忘掉中途的挣扎，发明通用建议去填满类别。说明页的要求是：每条候选都必须来自会话自己的记录。你不能追溯到具体时刻的，丢掉。严重程度排序也只是初稿：安静而昂贵的失误，可能排在吵而便宜的下面。</p>
  <p>怎样才算它在工作，说明页列了这些：每条候选都指回会话里的具体时刻，不是通用最佳实践；重复失误变成会失败的检查，<code>AGENTS.md</code> 随时间变短而不是变长；检查已有却没接上时，发现是去接，不是再造一个；下一场同类任务，代理更快找到它要的东西。</p>
</details>

## 示例
{: #example}

贯穿场景仍是前几课那台 ESP32 充电桩固件。你懂 OCPP 1.6。你不懂这些技能。上一课的模拟里，标准和规格并排审完，并停在调用之前。假定你在自己的仓库里已经另做完一次实现：接触器打开时发一条 StatusNotification；过程中代理找状态机文件找了很久，又漏掉「打开是指接触器吸合」这条已经写进词汇表的判断。眼下的卡点不是再实现一次，也不是再审一次差异。卡点是：若不改环境，下一会话仍会在同一处迷路，或再漏同一类判断。

不用 retro 时，你会只修这一次差异，或者把一句新教训塞进总是加载的 `CLAUDE.md`。用了它、却要它直接改产品代码，说明页认为它走错了对象。用了它、却让它自动装钩子，说明页认为它越过了「只提议」。这就是这一课要你先看见的地方。

环境和前提：一个已经有固件仓库的目录，技能按作者的安装说明装好。手头有一次值得回顾的会话记录，或当前会话里还能看见那些挣扎。本示例不要求你现在安装，也不要求你现在调用。你在读这一课，不在桩上操作。下面全部是模拟，不是在你的机器上、也不是在 WSL 里实测过的记录。

在哪里操作：若以后调用，是 Claude Code 的对话输入框。怎么调用：输入斜杠 `/retro`，然后把下面这段粘贴进去。Codex 的官方安装命令见上一节；本页没有给出选择器里要点哪一项，所以这里不演示点选。

本课不要现在真的送出这段。说明页没有一个停在「只打印候选、不写文件」之后的额外批准闸门；它的设计本身是只提议，但真的调用仍会去读会话、加载写法参考。下面先给你将要粘贴的字，再给你一段模拟的开口，然后停。

将要粘贴的输入：

<pre class="echo"><code>Review this session only.
The agent searched a long time for the OCPP state-machine file.
It also missed the glossary rule: open means the contactor closes, not the connector lock.
Propose environment changes only: navigation pointer, check, or reviewer standard.
Do not edit product firmware.
Do not install hooks.
Do not write files until I pick a candidate.
List candidates by severity first.</code></pre>

最后几句是这一课加上的停。说明页自己的步骤已经是「只提议」；「等我选了再写」是你的约束，用来把停点写清楚。模拟里，它若按说明页的「改环境、不改代码；只提议」来开口，会像下面这样，然后就该停。

模拟回显，不是实测：

<pre class="echo"><code>Session: current.
Candidates will be environment-only.
I have not edited firmware, and I have not installed hooks.
I will list candidates by severity and wait for your pick.</code></pre>

<p class="stop">停在调用之前，也停在任何写入之前。本课的过关不输入这条斜杠去真的运行，不创建提交，不修改源文件，不装 pre-commit，不改 CI，不编译，不给充电桩刷写，也不让接触器吸合。若你以后在自己的仓库里真的调用，先确认候选都能指回会话里的具体时刻；机械项优先变成检查，判断题才进审查标准；总是加载的文件只留导航指针。写固件、刷桩、改继电器，仍不是这一课的输出。</p>

会看到什么：这一课若保持模拟，你只在纸上或对话草稿里看到那段复述。仓库里没有新的改动。它不会去修 StatusNotification 那一次差异。你不会在这一课里看到它真的写下 `CODING_STANDARDS.md`。grill-me 是下一课的事。主链在本课收束。

常见出错：你真的送出了这段，它开始改固件。先看工作区有没有产品文件变动。有，就还没停在「改环境」上。另一个常见出错，是它把教训写进 `CLAUDE.md` 长文。说明页把机械项推向检查，把判断题推向审查标准。再一个出错，是它自动装钩子或接到每次会话之后。说明页写它等你选。还有一个出错，是候选全是通用最佳实践，指不回这次找文件或漏词条的时刻。说明页要求丢掉那些。

自检：看有没有新的提交，看有没有新的钩子配置。这一课若保持模拟，两处都应该没有。复述里仍是环境候选，并且在等你选。

过关标准：你能复述「它改环境，不改这一次代码；只提议，等你选；机械项变检查，判断题进审查标准；总是加载的文件只留导航」。仓库里没有被这次阅读改动的文件，也没有新的提交。你还没有给桩上电，也没有刷写。
