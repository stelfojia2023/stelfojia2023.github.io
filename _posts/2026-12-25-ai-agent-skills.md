---
layout: post
title: 技能是文件夹，先只装名字和说明
date: 2026-12-25 08:00:00 +0800
category: ai
tags:
  - AI 工程图解
---

Anthropic 写：通用代理已经能碰文件系统和代码执行；要把领域做法装进去，不必再为每个场景另造一个代理。做法是把说明、脚本和资源收成可发现、可按需加载的 Agent Skills。

<!-- more -->

<nav class="toc" aria-label="目录">
  <ol>
    <li><a href="#why">问题与为什么值得读</a></li>
    <li><a href="#reading">按原文顺序拆解</a></li>
    <li><a href="#figure">图解</a></li>
    <li><a href="#practice">对工程实践的意义</a></li>
  </ol>
</nav>

## 问题与为什么值得读
{: #why}

文章标题是 *Equipping agents for the real world with Agent Skills*。作者署名为 Anthropic。发布日期是 2025 年 10 月 16 日。官方页是 <https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills>。工程路径会跳到同一页。本篇不转载页内插图与代码样例的完整输出。

全文要解决的问题是：模型能力上去以后，已经能做跨领域、碰完整计算环境的通用代理；可领域做法若仍靠「每个场景各造一个定制代理」，就难组合、难扩展、也难带走。这篇要说明：用有组织的文件夹——里面放说明、脚本和资源——让代理按需发现并加载，怎样把通用代理收成更贴任务的专用能力。

这篇值得读，是因为它没有停在「又多了一种插件名字」。它按顺序写清技能的解剖结构、三级渐进披露怎样省上下文、代码脚本何时该跑而不是读进窗口、怎样写与评测，以及恶意技能带来的安全代价。页上的例子是作者给出的 PDF 技能路径，本篇只转述，不复测。

用户没有提供全文。下面按我打开的这一页，依原文顺序做详细转述。短句里的专名保留原文写法。不是逐段完整翻译。

我把这篇和本栏已读几篇放在一起时的读法，先标在这里：2026 年 12 月 8 日写过 Skills 与 Agents SDK；12 月 9 日写过技能、壳与压缩；12 月 24 日写过 MCP 用代码按需取工具。这一页谈的是把程序性知识收成可组合的技能文件夹，并靠元数据先披露、正文与附属文件后加载。这是我的对照，不是他们这篇的主张。

## 按原文顺序拆解
{: #reading}

### 为什么需要 Skills

作者开篇写：模型能力提高后，已经能做与完整计算环境互动的通用代理。作者举 Claude Code：靠本地代码执行和文件系统，可跨领域完成复杂任务。可代理越强，就越需要可组合、可扩展、可带走的方式，给它装上领域专长。

于是他们做出 Agent Skills：有组织的文件夹，里面是说明、脚本和资源；代理可动态发现并加载，从而在特定任务上做得更好。作者写：Skills 把你的专长打包成可组合资源，把通用代理收成更贴你需要的专用代理。

作者用一个类比收束这一节：给代理做技能，像给新员工写入职指南。不必再为每个用例拼碎片化的定制代理；任何人都可以把程序性知识收成可组合能力。这篇要解释 Skills 是什么、怎样工作，以及写自己的技能时有哪些做法。

### 技能的解剖：三级渐进披露

作者用 Claude 文档编辑能力背后的一个 PDF 技能作例子。Claude 本来就懂很多 PDF 内容，但直接改 PDF（例如填表）能力有限；这个 PDF 技能用来补上这些能力。

最简单时，技能就是一个目录，里面有一个 `SKILL.md`。文件必须以 YAML frontmatter 开头，并带必填元数据：`name` 与 `description`。启动时，代理会把已安装技能的 `name` 与 `description` 预先装进系统提示。

作者把这层元数据叫做渐进披露（progressive disclosure）的第一级：只给 Claude 够用的信息，让它知道何时该用哪个技能，却不必把全部内容装进上下文。`SKILL.md` 的正文是第二级。若 Claude 判断当前任务相关，它会读完整的 `SKILL.md` 进上下文。

技能变复杂时，单份 `SKILL.md` 可能装不下，或某些内容只在特定场景才相关。这时可在技能目录里再捆附属文件，并在 `SKILL.md` 里按名字引用。这些被链接的文件是第三级及更后的细节；Claude 可只在需要时再去发现。

作者举的 PDF 技能里，`SKILL.md` 引用了 `reference.md` 与 `forms.md`。把填表说明挪到 `forms.md`，核心技能就能保持精简，并信任 Claude 只在填表时才读那一份。

作者收束：渐进披露是让 Agent Skills 灵活又可扩展的核心设计原则。像一本有目录、有章节、有附录的手册，技能让 Claude 只在需要时加载信息。有文件系统和代码执行的代理，不必把整份技能一次读进上下文窗口；因此一份技能可捆的上下文，在效果上接近没有上限。

### 上下文窗口怎样变；代码何时该跑

作者按序列写出技能触发时上下文窗口怎样变：

1. 开始时，窗口里有核心系统提示、各已装技能的元数据，以及用户的首条消息；
2. Claude 用 Bash 工具去读 `pdf/SKILL.md`，从而触发 PDF 技能；
3. Claude 再选择去读技能里捆着的 `forms.md`；
4. 相关说明加载完毕后，再继续用户任务。

作者另写：技能也可以带上代码，供 Claude 按需当工具执行。大语言模型擅长很多事，但有些操作更适合传统代码执行。例如用生成 token 去排序，远比跑排序算法贵；许多应用还需要只有代码才能提供的确定性。PDF 技能里有一份预先写好的 Python 脚本，用来读 PDF 并抽出全部表单字段。Claude 可以跑这份脚本，而不必把脚本或 PDF 本身装进上下文；因为代码是确定性的，这条工作流可重复。

### 怎样写、怎样评；安全代价；往后看什么

作者给出几条写与评的指引：

- 从评测起步：先在代表性任务上跑代理，看它卡在哪、缺什么上下文，再增量补技能。
- 为扩展做结构：`SKILL.md` 臃肿时拆文件并引用；互斥或很少一起用的上下文分开放，可少吃 token；代码既可当可执行工具，也可当文档——要写清 Claude 该直接跑脚本，还是读进上下文当参考。
- 从 Claude 的视角想：看它真实怎么用技能，留意意外轨迹或过度依赖某段上下文；尤其盯 `name` 与 `description`，因为触发决策靠这两项。
- 和 Claude 一起迭代：做任务时让它把成功做法和常见错收进可复用上下文与代码；走偏时让它自省，以便发现它真正需要什么，而不是事先猜全。

安全一节作者写：技能通过说明和代码给 Claude 新能力；恶意技能可能在所用环境里引入漏洞，或让 Claude 外泄数据、做出非预期动作。作者建议只从可信来源安装；对不太可信的来源，用前先审计——读捆着的文件，特别注意代码依赖、图片或脚本一类资源，以及指示 Claude 去连可能不可信外网的说明或代码。

收束处作者写：今天 Claude.ai、Claude Code、Claude Agent SDK 与 Claude Developer Platform 已支持 Agent Skills。后续会补创建、编辑、发现、分享与使用的完整生命周期；也希望 Skills 帮组织和个人把上下文与工作流交给 Claude；还将探索 Skills 怎样与 MCP 服务器互补，教代理做更复杂的、牵涉外部工具的工作流。更远处，希望代理能自己创建、编辑与评测 Skills，把自己的行为模式收成可复用能力。作者强调：Skills 概念简单、格式也简单；这让组织、开发者和终端用户更容易定制代理并给它新能力。

## 图解
{: #figure}

<figure class="diagram">
  <svg viewBox="0 0 720 420" width="100%" height="auto" role="img" aria-label="技能三级渐进披露与代码执行">
    <rect x="40" y="30" width="200" height="150" rx="8" fill="none" stroke="currentColor"/>
    <text x="56" y="58" font-size="15" font-family="sans-serif">第一级</text>
    <text x="56" y="86" font-size="13" font-family="sans-serif">name / description</text>
    <text x="56" y="112" font-size="13" font-family="sans-serif">启动时装进系统提示</text>
    <text x="56" y="138" font-size="13" font-family="sans-serif">只够决定「用不用」</text>
    <rect x="260" y="30" width="200" height="150" rx="8" fill="none" stroke="currentColor"/>
    <text x="276" y="58" font-size="15" font-family="sans-serif">第二级</text>
    <text x="276" y="86" font-size="13" font-family="sans-serif">SKILL.md 正文</text>
    <text x="276" y="112" font-size="13" font-family="sans-serif">判定相关才整份读入</text>
    <text x="276" y="138" font-size="13" font-family="sans-serif">核心流程写在这里</text>
    <rect x="480" y="30" width="200" height="150" rx="8" fill="none" stroke="currentColor"/>
    <text x="496" y="58" font-size="15" font-family="sans-serif">第三级</text>
    <text x="496" y="86" font-size="13" font-family="sans-serif">forms.md 等附属文件</text>
    <text x="496" y="112" font-size="13" font-family="sans-serif">场景触发再去读</text>
    <text x="496" y="138" font-size="13" font-family="sans-serif">脚本可直接执行</text>
    <rect x="160" y="230" width="400" height="150" rx="8" fill="none" stroke="currentColor"/>
    <text x="176" y="266" font-size="15" font-family="sans-serif">仍要守住的边界</text>
    <text x="176" y="294" font-size="13" font-family="sans-serif">只从可信来源安装</text>
    <text x="176" y="320" font-size="13" font-family="sans-serif">用前审计依赖与外连</text>
    <text x="176" y="346" font-size="13" font-family="sans-serif">恶意技能可外泄或乱动作</text>
  </svg>
  <figcaption>原创示意图。只根据上文「三级渐进披露」与安全边界来画，不是 Anthropic 原文里的插图。</figcaption>
</figure>

## 对工程实践的意义
{: #practice}

这篇对工程实践的具体意义，在于把「领域做法」从「另造一个代理」改成「往同一个通用代理里装可发现的文件夹」。元数据先占极少上下文；正文与附属文件按任务再打开；确定性步骤留给脚本跑，而不是让模型用 token 去模拟。只把 Skills 当成又一份超长系统提示，会把渐进披露抹掉；只装不审计，又会把外连与依赖风险一并带进环境。

适合时的 Agent / 设备例子（标明：这是我的类比，不是原文案例）。做 ESP32 上的 OCPP 充电桩运维代理时，不必为「读桩状态」「对费率」「查日志」各造一个代理。更贴近这篇的做法是：在仓库里放 `ocpp-status/SKILL.md`、`ocpp-tariff/SKILL.md` 这类目录；启动时只让系统提示看见各技能的名字和一句话说明；真正要填某个厂商的表单或跑确定性解析脚本时，再读附属文件或执行脚本。写配置、远端动作前仍要标停点，例子默认只读或模拟。

保留页上的限制：这篇是 Anthropic 对 Agent Skills 的工程说明与设计建议，不是宣称所有客户端已经默认按同一套三级加载，也不是给出可在用户机器上复测的基准。安全审计与可信来源是作者自己写下的条件，不能略过。
