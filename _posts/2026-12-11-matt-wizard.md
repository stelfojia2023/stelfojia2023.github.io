---
layout: post
title: 第16课：脚本你自己跑，代理只写到交接
date: 2026-12-11 08:03:00 +0800
category: matt
tags:
  - Matt 技能课
---

wizard 生成一份交互式 bash 脚本，按阶段带人走过只有人能点的设置：打开后台、复制密钥、写入 `.env` 或 GitHub secrets。代理写脚本，不替你跑。你确认阶段列表之前，它不落盘。这一课停在调用之前。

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

这一课讲 Matt Pocock 的技能 `wizard`。官方说明页是 <https://www.aihero.dev/skills-wizard>。官方技能文件是 <https://github.com/mattpocock/skills/blob/main/skills/engineering/wizard/SKILL.md>。模板脚本是 <https://github.com/mattpocock/skills/blob/main/skills/engineering/wizard/template.sh>。仓库说明是 <https://github.com/mattpocock/skills/blob/main/README.md>。本课是本站的第 16 课。上一课是 triage。说明页把它写成随时可伸手的独立项，不是主链上的一步。卡住你的若是必须过人后台的那几步，它就写一份可执行的向导，而不是把步骤丢进聊天记录里滑走。本课只讲 `/wizard`。

未获准全文转载。每个来源只摘不超过 25 个英文词，其余用我的话说明。

说明页的短摘：

> The agent writes the script; it never runs it.

技能文件的短摘，不是和上一句连在一起的原文：

> Don't invoke this for steps the agent can perform itself.

官方顺序我按 <https://www.aihero.dev/skills> 上印出的栏目核对，不按发布时间。这一页的 Engineering 栏，在 wizard 之后是 implement-spec。Shaping 栏里尚未单讲的 prototype、research 仍排在 improve-codebase-architecture 之前。已核验的游标已经走到 wizard，本课不倒回去重排。总览和说明页不一致时，跟说明页上的用法，下一课的目录位置跟总览栏的顺序。下一课因此进入尚未单讲的 `implement-spec`，说明页在 <https://www.aihero.dev/skills-implement-spec>。

说明页写：向导是一份程序，不是一张步骤清单。脚本按顺序跑每个阶段，并保住你输入的值。你的部分是点击、粘贴、按 Enter。代理写脚本；你在自己的机器上跑。它也可以在代理撞上「钥匙铸不出来、后台点不到」时自己伸手，而不是把六条编号步骤倒进聊天。

说明页写，适用场景包括：新同事要先配好六个服务才能启动；一次性迁移要按顺序扳开关；项目要从状态 A 走到状态 B；你正要把这些步骤写进 README，不如写成可执行、步骤过期会明显失败的脚本。不要用它来决定做什么；那是 grill-with-docs 和 to-spec 的事。

生成向导没有额外前提。它写出的脚本跑在 bash 上；某阶段要写 GitHub secret 或 variable 时才用到 `gh`。`gh` 缺失或未登录时，运行不失败：那一阶段给出警告，收束摘要告诉你要手工设什么。

技能文件写的过程分四步。先界定范围：读仓库，不要冷问。看 `.env*`、`docker-compose*`、框架配置，以及 `.github/workflows/` 里每一处 `secrets.*` / `vars.*`。这些引用就是向导必须产出的值。然后把有序的阶段列表和每阶段产出的值给你确认；你可增、删、改序。再给每一阶段画出人要走的路径，例如「Dashboard → Developers → API keys → Reveal test key → copy」。不知道当前界面时，要问你或查文档，不要编造点击。最后才复制 `template.sh`，在 `STAGES` 标记下写阶段；标记以上的库不要手改。静态检查用 `bash -n`，有 `shellcheck` 就跑；不要替你端到端跑，因为脚本会开浏览器并等人输入。

说明页写，模板已经解决体验：进度与剩余时间、确认门、跨平台打开 URL（含 WSL）、密钥隐式输入、幂等的 `.env` 写入、`gh secret` / `gh variable`、以及收束时分别列出写了什么、跳过了什么。`STAGES` 以上固定，每个向导行为一致。一次性的脚本默认用完可删；下一个人也要走的，才提交并在 README 里链接。

说明页还写了几处边界。密钥不会进模型上下文，前提是你在运行时由脚本捕获；若你在界定范围时把密钥贴进聊天，它就和任何粘贴一样进了上下文。中途没有返回键；阶段 3 打错就 Ctrl-C 再跑，已经写入 `.env` 的值会作为默认值回填。它会读仓库里已有的配置，但不会去查第三方服务里你是不是已经建过账号。它不是主链上的一环；常见猜测是 grill → to-spec → wizard，可以，但触发条件是「出现了必须人点的步骤」，可以在开工前、建造中或上线后。说明页写它现为 model-invoked，所以代理撞墙时可以自己伸手；你仍可输入 `/wizard`。它已从 `in-progress/` 毕业到 `engineering/`，行为没有因毕业改变。

## 中文翻译与讲解
{: #explain}

先译短摘。说明页那句的意思是：代理写脚本，它从不替你跑。技能文件那句的意思是：代理自己能做的步骤，不要调用这一项。我的理解：向导的边界是「人必须点的那几下」，不是「把所有安装说明再生成一遍」。

作者的说法是：这一项站在自动化停住、人必须点击的那条线上。它先让你确认阶段列表，再写脚本；脚本由你跑。我的理解：把它当成「把会滑走的聊天步骤，收成一份可重复跑的交接程序」，不要当成「让代理替你登录第三方后台」。

不用它，会卡在这里：固件仓要接一只只读的 OCPP 报文夹具服务，本地 `.env` 和 CI secret 都要同一枚测试钥，可是钥只能在服务商后台点「Reveal」之后复制。若把六步写进聊天，滑过去就没了；若让代理「你去配好」，它既打不开你的浏览器，也不该经手那枚钥。上一课 triage 只给外来单贴建议标签。这一课连标签都不进。它先问：人必须点的阶段有哪些，你点头之后才写脚本。

按说明页和技能文件合在一起的用法，做这六步。这六步是人怎样开车：

1. 确认下一步卡住的是人必须做的事：铸不出的钥、点不到的后台、一次性迁移。代理自己改得了的代码或命令，不要送进 wizard。
2. 输入 `/wizard`，或用白话说明你卡在哪一段设置。先让它读仓库里的 `.env*`、compose、工作流里的 `secrets.*` / `vars.*`。
3. 等它给出有序的阶段列表，以及每一阶段要写出的值、写到哪里、是不是密钥。这时脚本还不应落盘。
4. 你确认、增删或改序之后，才允许它按模板写阶段。每个阶段先打开 URL，再问值；密钥用隐藏输入；不可逆动作前要确认。
5. 看它有没有做静态检查：`bash -n`，能跑 `shellcheck` 就跑；并追踪每个值是否落到界定时说的位置，每个 `set_secret` 名是否对得上 CI 里的 `secrets.*`。
6. 只有你自己在本机跑脚本。本课示例不停在真的调用，也不进入真的打开浏览器或写入 `.env`。

术语。wizard，向导：一份分段行走的 bash 脚本，不是聊天里的步骤列表。stage，阶段：一屏上的一个专注任务；阶段之间清屏。template.sh，模板：`STAGES` 以上是固定库，不要手改。ask_secret，隐藏输入密钥。write_env / set_secret，把值写入 `.env` 或 GitHub secret。这些是我用普通话给说明页和技能文件里的词做的定义。

容易混淆的一点：这一项和 setup-matt-pocock-skills。那一项配置的是这套技能本身；这一项为仓库里「别的」第三方设置生成路径。另一处：和 implement。建造若落到必须人点的凭证或切换，用向导盖住只有人能做的步骤；实现代码仍是 implement 的事。再一处：和聊天里贴步骤。聊天会滑走；脚本过期时会在那一阶段明显失败。

什么时候不用。第一，下一步代理自己就能做。技能文件写不要为此调用。第二，你还在决定做什么。用 grill-with-docs 或 to-spec。第三，你只要一句建议，不要可执行脚本。第四，你想让代理替你跑脚本、打开浏览器或经手密钥。说明页写代理不跑。第五，你把密钥在界定范围时贴进了聊天。说明页写那会进上下文。

客户端的写法要分开。Claude Code 用斜杠 `/wizard`。说明页写它现为 model-invoked，Codex 里也可写作 `$wizard`，或直接描述你卡在哪段设置。仓库 README 把它放在 Engineering。说明页没有另外写出一套 Codex 选择器的点选步骤。所以下面的示例只演示已经写明的斜杠。这些安装行来自今天看到的说明页和总览页，不是本课要你现在去执行的步骤。

<details>
  <summary>临时脚本与提交、下一课</summary>
  <p>默认临时：一次性迁移、个人设置，跑完可删。下一个人也要走的设置路径，才提交并在 README 里链接，避免下一个人再问代理重讲一遍。</p>
  <p>中途不能回退：打错就 Ctrl-C 再跑；已写入 <code>.env</code> 的值会作为默认回填。不要在本课里把「再跑一次」理解成代理替你重跑。</p>
  <p>它读仓库，不读第三方账号是否已存在。账号建过但密钥没落盘，仍会带你去后台取。</p>
  <p>下一课进入 <code>implement-spec</code>。目录的 Engineering 栏把它排在 wizard 后面。它一次建造整份规格，并可并行子代理。prototype 和 research 在目录里更靠前，本课不把游标退回到那里。</p>
</details>

## 示例
{: #example}

贯穿场景仍是前几课那台 ESP32 充电桩固件。你懂 OCPP 1.6。你不懂这些技能。上一课的模拟停在 triage：外来单先得到一个类别和一个状态，点头之前不改标签。眼下卡点不再是「外来单怎么标」。卡点是：联调要用一只只读报文夹具服务，本地 `.env` 的 `FIXTURE_API_KEY` 和 CI 的 `secrets.FIXTURE_API_KEY` 都要同一枚测试钥，而钥只能在服务商后台点开后复制。若把步骤写进聊天，滑走就没了；若让代理「你去配」，它既不能点你的后台，也不该经手密钥。

不用 wizard 时，你会在聊天里留下一串会过期的点击说明，或把密钥贴进对话。用了它、却在阶段列表还没确认时就让它「直接写好并运行」，说明页认为它还没走到交接。用了它、却拿去实现接触器时序，说明页认为那是别的课的事。这就是这一课要你先看见的地方。

环境和前提：技能按作者的安装说明装好。本示例不要求你现在安装，也不要求你现在调用。你在读这一课，不在桩上操作，也不在浏览器里打开第三方后台。下面全部是模拟，不是在你的机器上、也不是在 WSL 里实测过的记录。

在哪里操作：若以后调用，是 Claude Code 的对话输入框。怎么调用：输入斜杠 `/wizard`，然后把下面这段粘贴进去。Codex 也可按说明页写 `$wizard`；本页没有给出选择器里要点哪一项，所以这里不演示点选。

本课不要现在真的送出这段。说明页写，真的调用会读仓库、可能写入脚本文件，并在你本机跑时打开浏览器、写入 `.env` 或 secret。下面先给你将要粘贴的字，再给你一段模拟的开口，然后停。

将要粘贴的输入：

<pre class="echo"><code>Scope a wizard for the read-only OCPP fixture service.
Values needed: FIXTURE_API_KEY in .env and
as GitHub secret FIXTURE_API_KEY.
Read .env.example and .github/workflows first.
Show the ordered stages and destinations.
Do not write the script yet.
Do not open a browser.
Do not run any command that writes secrets.
Stop after the stage list for my confirmation.</code></pre>

最后几句是这一课加上的停。说明页自己的门就是「先确认阶段，再写脚本；代理不跑」；「先别写文件、先别开浏览器」是你的约束，用来把停点放在它落盘或你开始点后台之前。模拟里，它若按说明页的「先界定再确认」来开口，会像下面这样，然后就该停，而不是写 `scripts/fixture-wizard.sh`。

模拟回显，不是实测：

<pre class="echo"><code>Scope only. No script written.
Stage 1: open fixture dashboard → API keys
         → reveal test key (secret)
Stage 2: write FIXTURE_API_KEY to .env
Stage 3: set GitHub secret FIXTURE_API_KEY
Confirm, reorder, or drop before I author stages.</code></pre>

<p class="stop">停在调用之前，也停在任何脚本落盘、浏览器打开、`.env` 写入、GitHub secret 写入和固件编辑之前。本课的过关不输入这条斜杠去真的运行，不打开第三方后台，不粘贴密钥到聊天，不编译，不给充电桩刷写，也不让接触器吸合。若你以后在自己的对话里真的调用，先看它是在交出阶段列表，还是已经写了脚本或开始要密钥；列表放在你面前，就停。要改外来单的标签，是上一课的事。一次建造整份规格，是下一课 implement-spec 的事。写固件、刷桩、改继电器，仍不是这一课的输出。</p>

会看到什么：这一课若保持模拟，你只在纸上或对话草稿里看到有序阶段和每值的去处。仓库里没有新的向导脚本。`.env` 没有新键。CI secret 没有变。它不会去实现夹具客户端。你不会在这一课里看到 triage 的标签变更，也不会看到 implement-spec 的并行建造。

你在纸上就能做出的最小产物是四行，不必运行技能。卡点：夹具测试钥既要进 `.env`，也要进 `secrets.FIXTURE_API_KEY`。建议阶段：打开后台取钥；写入 `.env`；设置 GitHub secret。门：你确认列表之前，不写脚本。停点：脚本由你本机跑；密钥不贴进聊天。这是演示用的草稿，不是已经提交的 `scripts/` 文件。

常见出错：你真的送出了这段，它还没等你确认就写了脚本或开始要密钥。先看仓库里有没有新的向导文件，对话里有没有出现密钥正文。有了，就还没停在阶段列表上。另一个常见出错，是下一步其实代理自己能做，却送进 wizard。技能文件写不要。再一个出错，是在界定范围时把密钥贴进聊天。说明页写那会进上下文。还有一个出错，是让代理「你跑一下脚本」。说明页写代理不跑。再一个出错，是问题其实要建造整份规格，却停在这一项。那是下一课。

自检：看仓库有没有被这次阅读写入向导脚本，看对话里有没有在确认前就出现密钥或 `gh secret` 写回显。这一课若保持模拟，两处都应该没有。复述里仍停在「有序阶段、你确认前不落盘、脚本你自己跑」上。

过关标准：你能复述「它写脚本，不替你跑；先确认阶段再落盘；密钥运行时捕获，不靠聊天粘贴；模板库不要手改；一次性默认用完可删；代理能做的步骤不要调用它」。纸上有一张卡点、一份阶段列表、一个停在「确认前不写脚本」的句子。仓库里没有被这次阅读改动的产品文件，也没有被这次阅读写入的 secret。你还没有给桩上电，也没有刷写。
