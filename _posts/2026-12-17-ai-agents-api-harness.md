---
layout: post
title: 套具对方来养，沙箱你来选
date: 2026-12-17 08:00:00 +0800
category: ai
tags:
  - AI 工程图解
---

OpenAI 把驱动 Codex 的那套 harness 做成 Agents API：会话压缩、工具检索、子代理并行写进托管套具；计算环境仍由你选沙箱或自有基建。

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

文章标题是 *Introducing the Agents API*。页面署名为 OpenAI。页面日期写作 2026 年 9 月 10 日。官方页是 <https://openai.com/index/introducing-the-agents-api/>。本篇不转载页面上的客户引言配图与代码块以外的营销版式。

全文要解决的问题是：长跑代理要有人养 harness（套具：管理上下文、工具与子代理协调的那一层）、要有能跑几天的环境；OpenAI 把 Codex 背后那套套具与基建，以 Agents API 公测形式交给开发者，并说明沙箱可选、压缩与工具检索怎么进 API、多代理怎样扇出。

这篇值得读，是因为它不是只换一个模型名。它把「谁养套具」和「谁管沙箱」拆开写：一次 API 调用里指定任务、模型、工具与环境；OpenAI 托管 harness；你选 OpenAI 托管沙箱、自有基建，或合作方沙箱。客户引言里出现的评测分、时延、成本与失败率，是他们自己的说法，不是我复测的数。

用户没有提供全文。下面按我打开的这一页，依原文顺序做详细转述。短句里的专名保留原文写法。不是逐段完整翻译。我没有复测文中的评测分、时延倍数或失败率下降。

我把这篇和本栏已读的几篇放在一起时的读法，先标在这里：先前写过 Responses API 的计算机环境、Codex 沙箱内部、长任务 harness，以及 Anthropic 的托管代理接口。这一页谈的是：同一家把 Codex harness 版本化开放成 API，并把压缩、工具检索、子代理写进默认路径。这是我的对照，不是他们这篇的主张。

## 按原文顺序拆解
{: #reading}

### 开篇：为什么要 Agents API

页面开篇说：他们在把 Codex 与 ChatGPT for Work 扩到大量用户时，学到长跑代理在实践里需要什么。有用的代理需要强大的 harness：管理上下文、高效用工具、协调子代理；也需要能可靠跑上几天的基建，以及能读写文件、跑代码、保存中间结果的环境。

今天他们推出 Agents API，公测。它把驱动 Codex 的那套 harness 与基建，用简单、灵活的 API 交给开发者。

### 客户怎么说（页面上的引言）

页面列出多条客户引言。原文观点是他们各自的表述。例如 Ciridae 称评测分从 0.71 到 0.85，子代理流程带来约 4 倍时延下降；SafetyKit 称迁移后单案成本约降 60%，时延与 token 效率改善；Hypha 称把 harness 与沙箱分开后，失败代理响应约降 86%；Dwelly 称能把工作扇到数百代理异步跑再收集结果。这些数字是引言作者的说法。我没有复测。页面把它们放在「What our customers are saying」一节，用来说明他们希望 API 解决的那类摩擦。

### 一次调用建云代理

页面写：用一次 API 调用，指定任务、模型、工具与环境，就能建生产可用的代理。示例用 `client.beta.agents.sessions.create`，模型写 `gpt-6-astra`，工具可挂 MCP，并打开 `multi_agent`（例如最多 3 个并发子代理），再指定 `vault_ids` 与 `environment`（如 `openai_hosted`，以及 skills 目录）。输入可以是一段调查任务，要求把发现写进 `/workspace/outputs`。

原文主张：OpenAI 托管并维护 harness；你选择计算环境——OpenAI 托管沙箱、自有基建，或沙箱合作方。你把精力放在让代理独特的工具、知识与工作流上。页面用一句话收束：Agents API 用的是 Codex 背后同一套 harness 与基建。

### 选环境，以及托管沙箱

页面写：不同负载需要不同的算力、存储与部署。Agents API 让你选合用的沙箱。他们与 Blaxel、Cloudflare、Daytona、DigitalOcean、E2B、Modal、Oracle、Runloop、Vercel 等合作，覆盖全托管、VPC 内部署、不同文件与密钥存储、以及 CPU/GPU/内存与冷启动成本曲线。

对想快速起步的人，他们另推 OpenAI hosted sandbox：与 Codex、ChatGPT 同一套沙箱基建。OpenAI 供应并管理沙箱，代理在其中安全地跑代码、处理文件、产出制品；也可配置文件、包、skills 与插件。

### 演进中的 Codex harness：压缩、工具、子代理

页面写：模型能力一升级，往往要重做 harness，时间就不在应用本身上。Agents API 在每次模型发布时提供版本化的能力访问；他们与模型一起维护并改进 harness。举例：

第一，长会话上下文管理。为支持模型工作数小时，API 在会话接近上下文上限时自动 compact（压缩：把较早上下文压成代理续跑仍需要的信息）。开发者可做跨多个上下文窗口的工作流，而不必自写压缩逻辑。

第二，更高效地用更多工具。Tool search（工具检索）按需加载相关工具定义，帮助降低 token 与成本，并尽量保住模型缓存。Programmatic tool calling（可编程工具调用）让代理在代码里并行调用、串联操作、过滤或合并结果，只把相关结果带回上下文。API 支持 MCP、自定义函数，以及内置工具如网页搜索。

第三，用子代理并行。打开 multi-agent 后，API 可把复杂任务拆成独立块，委派给并行子代理；每个子代理自有上下文，主代理协调并汇总。页面说这可加快受益于并行的研究、分析与编码，而不必自建编排。

### 开源基础与起步说明

页面写：Agents API 由开源 Codex harness 驱动，开发者可查看协调模型调用、工具与上下文的核心逻辑；OpenAI 负责运营与维护，开发者可从公开代码库学习。公测对所有开发者开放；API 本身无额外费用，按代理使用的 token 与工具计费。他们指向 overview 与 quickstart，并说公测期间会根据反馈迭代，走向正式发布。

## 图解
{: #figure}

下面这张图只画这一页反复强调的一层关系：harness 由 OpenAI 托管演进；沙箱与任务仍由你指定；压缩、工具检索与子代理写在套具里。它不是原文插图。

<figure class="diagram">
  <svg viewBox="0 0 720 320" width="100%" height="auto" role="img" aria-label="Agents API：托管套具与可选沙箱">
    <rect x="40" y="30" width="200" height="90" rx="8" fill="none" stroke="currentColor"/>
    <text x="56" y="68" font-size="15" font-family="sans-serif">你的一次调用</text>
    <text x="56" y="92" font-size="13" font-family="sans-serif">任务 · 模型 · 工具</text>
    <rect x="280" y="30" width="200" height="90" rx="8" fill="none" stroke="currentColor"/>
    <text x="296" y="68" font-size="15" font-family="sans-serif">OpenAI harness</text>
    <text x="296" y="92" font-size="13" font-family="sans-serif">压缩 · 工具检索 · 子代理</text>
    <rect x="520" y="30" width="160" height="90" rx="8" fill="none" stroke="currentColor"/>
    <text x="536" y="68" font-size="15" font-family="sans-serif">你选的沙箱</text>
    <text x="536" y="92" font-size="13" font-family="sans-serif">托管 / 自有 / 合作方</text>
    <rect x="120" y="180" width="480" height="90" rx="8" fill="none" stroke="currentColor"/>
    <text x="136" y="222" font-size="15" font-family="sans-serif">长跑不自写压缩；并行不自建编排；环境边界仍在你这边</text>
    <text x="136" y="248" font-size="13" font-family="sans-serif">套具版本随模型升级；应用侧少重做胶水</text>
    <path d="M240 75 L280 75" fill="none" stroke="currentColor" stroke-width="1.5"/>
    <path d="M480 75 L520 75" fill="none" stroke="currentColor" stroke-width="1.5"/>
  </svg>
  <figcaption>原创示意图。只根据上文「托管 harness、可选沙箱、压缩/工具/子代理」来画，不是 OpenAI 原文里的插图。客户引言里的数字没有画进图里，因为那些是他们的说法，不是我复测的结果。</figcaption>
</figure>

## 对工程实践的意义
{: #practice}

对 AI 工程演进，这一页把「模型更强」和「套具谁养」拆开：若每次模型升级都要自写压缩与编排，应用团队会把时间耗在胶水上；版本化 harness 把那一层收成可跟随的默认路径。对实践的具体意义是：先分清哪些该进托管套具（上下文跨窗口、工具按需加载、子代理扇出），哪些必须留在你的环境边界（密钥、VPC、文件与设备）。

适合时的 Agent / ESP32·OCPP 例子（标明是类比，不是原文案例）：若你在云端跑一个排查 OCPP 1.6 心跳超时的代理，主代理可把「日志拉取」「依赖版本比对」「配置差异」委派给子代理；压缩负责跨小时会话不丢关键证据。但刷桩、改继电器、写生产固件，仍应停在沙箱与审批之外——页面谈的是云代理与沙箱选择，没有授权任何设备动作。类比停在「编排进 API、危险动作仍在边界外」这一层。
