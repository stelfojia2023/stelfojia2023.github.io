---
layout: post
title: 代理回路一次只推进一轮
date: 2026-12-03 08:00:00 +0800
category: ai
tags:
  - AI 工程图解
---

OpenAI 这篇把 Codex CLI 里的代理回路拆开：用户、模型、工具怎样一轮一轮接上，提示怎样拼出来，以及上下文窗口和提示缓存怎样一起管。它要解决的是，当代理能在本机改代码时，驾驭层到底在哪一步接管、哪一步停。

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

文章标题是 *Unrolling the Codex agent loop*。页面日期是 2026 年 1 月 23 日。作者署名 Michael Bolin，职务写的是 Member of Technical Staff。致谢里写了 Eric Mitchell、Michael Stauffer、Ronald Petty，以及 Codex 团队其余成员。我读的官方页是 <https://openai.com/index/unrolling-the-codex-agent-loop/>。原图留在那一页，本篇不转载。开源仓库指向 <https://github.com/openai/codex>。

全文要解决的问题是：Codex CLI 作为本地软件代理，怎样编排用户、模型和工具调用；一次「回合」里推理和工具可以循环许多次，却总要落到一条助手消息才交回控制权；提示越长，上下文窗口和提示缓存怎样一起成为工程约束。

这篇值得读，是因为它不是模型发布公告。它按官方驾驭层的真实路径，写出初始提示怎么拼、Responses API 怎么收事件、旧提示为什么要当新提示的精确前缀，以及压缩和零数据保留怎样互相牵制。数字、接口名和上限都留在正文里，不能挪去当别的代理的通过率。

用户没有提供全文。下面按我打开的这一页，依原文顺序做详细转述。短句里的专名保留原文写法。不是逐段完整翻译。我没有复现他们的 CLI，也没有打开文中点名但没有贴全文的那些仓库内文件。

我把这篇和上一篇放在一起时的读法，先标在这里：上一篇谈的是人掌舵、仓库当系统记录。这一页谈的是驾驭层怎样一次一次推进代理回路。这是我的对照，不是他们这篇的主张。

## 按原文顺序拆解
{: #reading}

### 系列开篇，先拆回路

他们写，Codex CLI 是跨平台的本地软件代理，要在本机上安全、高效地做出可靠的软件改动。自 4 月首次发布 CLI 以来，他们学到很多。这是系列第一篇，先讲代理回路：编排用户、模型和工具的那段核心逻辑。更细的设计决定，许多写在开源仓库的议题和拉取请求里。

术语上，「Codex」涵盖 CLI、Cloud 和 VS Code 扩展。这篇聚焦驾驭层：提供核心代理回路和执行逻辑，并通过 CLI 露出。文中把「Codex」和「Codex CLI」互换使用。

### 代理回路是什么

每个 AI 代理的中心都有「代理回路」。简化图是：代理先收下用户输入，编进给模型的文字说明，也就是提示；再向模型做一次推理；输出若是最终答复，回路在这一回合结束；若是工具调用，代理执行工具，把输出追加进提示，再问模型。如此重复，直到模型不再发工具调用，而是发出一条给用户的助手消息。

因为代理能执行会改本地环境的工具，它的「输出」不限于助手消息。软件代理的主产物常常是本机上写出或改过的代码。尽管如此，每一回合仍以一条助手消息收束，例如「我已经加上你要的 architecture.md」。从代理角度看，工作完成，控制权交回用户。

从用户输入到代理回应，图上这一段叫对话的一个回合（Codex 里叫一条线程）。一个回合里，模型推理和工具调用可以迭代许多次。你再往同一条对话发新消息时，历史——含先前的消息和工具调用——会进新回合的提示。

对话变长，用来采样模型的提示也变长。这很要紧：每个模型都有上下文窗口，是一次推理能用的最大 token 数，包含输入和输出。一个代理可能在单回合里做上百次工具调用，把窗口耗尽。因此，管理上下文窗口是代理的多项职责之一。

### 模型推理走 Responses API

Codex CLI 用 HTTP 请求打 Responses API 做模型推理。端点可配置，凡实现 Responses API 的端点都能用。正文举例：ChatGPT 登录走 `https://chatgpt.com/backend-api/codex/responses`；API 密钥走 `https://api.openai.com/v1/responses`；`--oss` 搭配本地 ollama 或 LM Studio 时默认 `http://localhost:11434/v1/responses`；也可接云厂商托管的 Responses API，例如 Azure。

### 拼出初始提示

终端用户不会把采样用的提示逐字写进 Responses API。你指定多种输入类型，由服务器决定怎样排成模型要吃的提示。可以把提示想成「一串条目」。

初始提示里，每条都带角色。`role` 表示权重，按优先级递减是：`system`、`developer`、`user`、`assistant`。

他们聚焦三个 JSON 字段：`instructions`（插进上下文的系统或开发者消息）、`tools`（模型可调用的工具列表）、`input`（文本、图像或文件输入列表）。

在 Codex 里，`instructions` 若配置了 `model_instructions_file` 就从那里读；否则用该模型自带的 `base_instructions`。模型专用说明放在 Codex 仓库并打进 CLI，例如 `gpt-5.2-codex_prompt.md`。

`tools` 符合 Responses API 的模式。对 Codex 来说，包括 CLI 自带的工具、Responses API 应向 Codex 开放的工具，以及用户经 MCP 服务器提供的工具。正文示例列了本地 `shell`、内置 `update_plan`、Responses API 的 `web_search`，以及用户配置里的天气 MCP。

`input` 在追加用户消息之前，Codex 会先插入若干条：一条 `role=developer`，描述只作用于 Codex 自带 `shell` 的沙箱（MCP 等其他工具不由 Codex 沙箱，须自管护栏）；可选的 `developer_instructions`；可选的「用户说明」，从多处汇聚，更具体的排后面——含 `$CODEX_HOME` 里的 `AGENTS.override.md` / `AGENTS.md`，再在默认 32 KiB 限额内从项目根到当前工作目录逐层收集，以及已配置技能的元数据和用法；再加一条 `role=user` 的环境上下文，写明当前工作目录和用户的 shell。做完这些，才追加用户消息，开对话。

服务器收到请求后，怎样把 JSON 收成提示：前三项的顺序由服务器定，不是客户端；其中只有系统消息的内容也由服务器控，`tools` 与 `instructions` 仍由客户端定。后面接上 `input`，提示才完整。然后采样模型。

### 第一回合：流式事件与精确前缀

这次 HTTP 请求开启对话的第一回合。服务器用 Server-Sent Events 回事件流。Codex 消费这些事件，再发成内部事件对象。`response.output_text.delta` 一类支持界面流式显示；`response.output_item.added` 一类会变成对象，追加进后续 Responses API 调用的 `input`。

若第一次请求里有两条 `response.output_item.done`——一条 `type=reasoning`，一条 `type=function_call`——再次问模型时，这些必须出现在 `input` 里，并带上工具输出。关键一点：旧提示是新提示的精确前缀。这是故意的，好让后续请求能用上提示缓存。

回路可以在推理和工具之间迭代许多次，提示继续变长，直到收到助手消息，这一回合才结束。CLI 把助手消息呈现给用户，并聚焦输入框，表示该用户继续。用户再答时，上一回合的助手消息和新用户消息都要追加进 `input`。

### 性能：二次方流量、缓存命中、压缩

他们自问：整段对话里，发给 Responses API 的 JSON 量是不是二次方增长？答案是对。Responses API 虽有可选的 `previous_response_id` 缓解，Codex 今天不用它，主要是为了请求完全无状态，并支持零数据保留（ZDR）配置。不用它，对提供方更简单；对选择 ZDR 的客户，也不用为支持该参数去存数据。ZDR 客户仍能受益于先前回合的专有推理消息，因为相关的 `encrypted_content` 可在服务器解密。OpenAI 保留 ZDR 客户的解密密钥，但不保留其数据。相关改动见文中点名的 PR #642 和 #1641。

一般而言，采样模型的成本压过网络流量，所以效率主攻采样。提示缓存因此重要：命中时，采样接近线性而不是二次方。缓存文档写：只有提示里的精确前缀匹配才能命中；静态内容放前，可变内容放后；图像和工具在请求间也必须相同。

会在 Codex 里造成缓存未命中的操作包括：对话中途改可用工具；改 Responses API 目标模型；改沙箱配置、批准模式或当前工作目录。团队引入新功能时必须小心。例如，MCP 工具最初的支持里，工具枚举顺序不一致，造成缓存未命中。MCP 服务器还可通过 `notifications/tools/list_changed` 动态改工具列表；在长对话中途照单全收，可能很贵。

配置中途变化时，他们尽量追加新消息反映变化，而不是改更早的消息：沙箱或批准模式变了，插入新的 `role=developer` 消息；工作目录变了，插入新的 `role=user` 环境上下文。

另一项要管的资源是上下文窗口。一般策略是：token 数超过阈值后压缩对话，用更短、仍能代表对话的条目列表替换 `input`。早期压缩要用户手动 `/compact`，用现有对话加自定义摘要说明去问 Responses API，再用摘要助手消息当后续 `input`。后来 Responses API 支持专用 `/responses/compact` 端点，更高效；返回的条目可替换先前 `input`，其中含 `type=compaction` 与不透明的 `encrypted_content`，保留模型对原对话的潜在理解。现在 token 超过 `auto_compact_limit` 时，Codex 自动用这个端点压缩。

### 下一篇预告

他们写，代理回路是 Codex 的基础，只是开始。后续篇会谈 CLI 架构、工具使用实现，以及沙箱模型。

## 图解
{: #figure}

下面这张图只画一处关系：一个回合里，提示怎样在「问模型」和「跑工具」之间变长，又怎样以助手消息交回用户。箭头不表示我测过延迟或命中率。32 KiB、精确前缀、`auto_compact_limit`，都是正文里的配置或机制，不是这张图算出来的。

<figure class="diagram">
  <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 480" width="100%" role="img" aria-labelledby="diagram-title diagram-desc">
    <title id="diagram-title">一个回合：提示前缀加长，直到助手消息交回</title>
    <desc id="diagram-desc">上方用户输入进入提示。中间循环：推理、工具、把输出追加进提示。下方助手消息结束回合。旁注强调旧提示是新提示的精确前缀，以及窗口与缓存。</desc>
    <rect x="0" y="0" width="720" height="480" fill="transparent"/>
    <rect x="40" y="24" width="640" height="52" rx="8" fill="none" stroke="currentColor"/>
    <text x="56" y="56" font-size="16" font-family="sans-serif">用户消息进入 input；历史也进同一条提示</text>
    <rect x="40" y="100" width="280" height="88" rx="8" fill="none" stroke="currentColor"/>
    <text x="56" y="136" font-size="15" font-family="sans-serif">Responses API 推理</text>
    <text x="56" y="164" font-size="14" font-family="sans-serif">流式事件 → 文本或工具请求</text>
    <rect x="400" y="100" width="280" height="88" rx="8" fill="none" stroke="currentColor"/>
    <text x="416" y="136" font-size="15" font-family="sans-serif">代理执行工具</text>
    <text x="416" y="164" font-size="14" font-family="sans-serif">输出追加进 input</text>
    <path d="M320 144 H400" fill="none" stroke="currentColor" stroke-width="1.5"/>
    <path d="M540 188 V220 H180 V188" fill="none" stroke="currentColor" stroke-width="1.5"/>
    <text x="220" y="214" font-size="13" font-family="sans-serif">旧提示须是新提示的精确前缀</text>
    <rect x="40" y="250" width="640" height="72" rx="8" fill="none" stroke="currentColor"/>
    <text x="56" y="282" font-size="15" font-family="sans-serif">收到助手消息 → 回合结束，控制权交回用户</text>
    <text x="56" y="308" font-size="14" font-family="sans-serif">本机改动可以是主产物；收束仍要这条消息</text>
    <text x="40" y="370" font-size="14" font-family="sans-serif">上下文窗口含输入与输出；单回合可有很多次工具调用。</text>
    <text x="40" y="398" font-size="14" font-family="sans-serif">缓存命中靠精确前缀；中途改工具、模型或沙箱会未命中。</text>
    <text x="40" y="426" font-size="14" font-family="sans-serif">超过 auto_compact_limit 时自动压缩；不用 previous_response_id 以保无状态与 ZDR。</text>
    <text x="40" y="454" font-size="14" font-family="sans-serif">32 KiB 是正文写的项目说明收集上限默认值，不是通用容量。</text>
  </svg>
  <figcaption>原创示意图。只根据上文「一个回合内推理与工具循环，提示保持精确前缀，以助手消息交回」来画，不是 OpenAI 原文里的插图。原文的图留在官方页。</figcaption>
</figure>

## 对工程实践的意义
{: #practice}

这篇文章对工程实践的意义，是把「代理在本机干活」从一句黑箱，写成可以分开核对的回路约束。驾驭层负责拼提示、跑工具、把事件收回 `input`，并在助手消息处停住。旧提示必须是新提示的精确前缀，提示缓存才站得住；中途改工具列表、模型或沙箱，会把命中打掉。对话变长时，窗口和压缩是同一条线上的两个闸门；为了无状态和 ZDR，他们宁可不用 `previous_response_id`，接受客户端侧更重的提示管理。32 KiB、`auto_compact_limit`、MCP 通知改工具列表，都是正文写明的机制或默认，不能写成别的仓库已经测过的数字。

下面是我写的一个 ESP32 与 OCPP 例子，用来把「精确前缀、工具输出回灌、助手消息才交回」放在充电桩固件上。它不是原文的例子。我没有复现 Codex CLI，也没有在桩上试过。OCPP 是桩和中央系统之间的通信协议。StatusNotification 是桩上报状态的一类报文。接触器吸合，是电路接通。

现场若让代理改「接触器打开时发一条 StatusNotification」的固件，一个回合里它可能先 `shell` 列目录，再读状态机文件，再改一处，再跑只读检查。按这篇的分法，每一次工具输出都要回到同一条越来越长的提示里，并且保持精确前缀；中途若突然换一套 MCP 工具顺序，或改了工作目录却去改更早的环境消息，就会像他们写的缓存未命中。回合结束的信号不是「文件已经改了」，而是助手消息已经发出、控制权交回。我没有做这次核对。他们写的 32 KiB 项目说明上限和自动压缩阈值，都是 Codex 那一页的配置，不是这只桩的容量。

<p class="stop">停在读取和这张分层。这个例子不改固件，不编译，不给充电桩刷写，不让接触器吸合，不远程启动充电，也不改桩上的配置。那些是写入和设备操作。真的调用代理去改仓库，是下一步的写入，不在这一篇的演示里做。</p>

未验证的部分：我没有比较「保持精确前缀」和「中途重写早期工具列表」哪一个更能让下一轮少重复读同一份状态机。他们在 Responses API 和 ZDR 上的取舍，不能写成这只桩的网络条件。充电桩上会不会同样有效，这一篇没有写。
