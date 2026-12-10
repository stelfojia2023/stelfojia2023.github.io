---
layout: post
title: 记忆是可改的笔记，历史是旧会话原文
date: 2026-12-11 08:00:00 +0800
category: ai
tags:
  - AI 工程图解
---

OpenAI 把跨会话的长期能力拆成两样工具：`memory` 存可编辑笔记，`history` 去搜过去会话里的原文。商店、修订号、按路径检索，都写在 Agents API 的指南里。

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

文章标题是 *Reuse memory and history across sessions*。发布在 OpenAI 的 Agents API 文档里。页面日期栏写作 2026 年 12 月 4 日。官方页是 <https://developers.openai.com/api/docs/guides/agents-api/sessions/memory-and-history>。本篇不转载页面上的截图。

全文要解决的问题是：代理在工作中会发现值得记住的偏好和结论，也会需要引用更早一次会话里说过的原话。Agents API 给这两种需求各做了一类一等工具：`memory` 和 `history`。

这篇值得读，是因为它不是「我们加了记忆」的发布公告。它按顺序写了：两类商店各装什么；怎样在建代理或建会话时挂上商店；笔记怎样带路径和修订号创建、更新、删除；历史怎样按商店浏览会话；一轮里同时用两样工具时，怎样核对它们各自取回了什么。接口名、状态码和限制都留在下面。

用户没有提供全文。下面按我打开的这一页，依原文顺序做详细转述。短句里的专名保留原文写法。不是逐段完整翻译。我没有用自己的 API 密钥去复跑文中的示例请求。

我把这篇和本栏已读的几篇放在一起时的读法，先标在这里：先前 Anthropic 写过会话日志在套具外面、以及托管代理的接口拆分；OpenAI 写过 Codex 的套具与沙箱。这一页谈的是 Agents API 里可编辑的记忆笔记，和可检索的旧会话原文。这是我的对照，不是他们这篇的主张。

## 按原文顺序拆解
{: #reading}

### 两样工具，两个商店

页面开篇说：代理在干活时，最好能存下并召回过去会话里的发现（memory），也能引用过去会话里的消息（history）。Agents API 对两者都提供一等支持。

你可以在创建代理时，或创建会话时（用会话覆盖代理的工具配置），给代理挂上 `memory`、`history`，或两者都挂。

页面用一张表分开两者：

| 工具 | 商店里装什么 | 代理能做什么 |
| --- | --- | --- |
| `memory` | 可编辑的文本笔记，每条有路径和修订号 | 搜索、读取、创建、更新笔记 |
| `history` | 接到这个商店上的那些会话的对话 | 搜索过去的对话，并读原始消息 |

你的应用可以直接管理笔记、列出历史商店里的会话，并检查每一轮工具实际取回了什么。

### 快速起步：先建商店，再建代理

要在应用里用这两样，先用 REST API 各建一个商店。需要把返回的 UUID 接到代理和各个会话上。

页面给出的形状是：对 `POST /v1/agents/history_stores` 和 `POST /v1/agents/memory_stores` 各发一次空对象，取出 `.id`。建代理时，在 `tools` 里写 `{ "type": "history", "store_id": "..." }` 和 `{ "type": "memory", "store_id": "..." }`。创建会话时，把返回的代理 `id` 当作 `agent_id` 传进去；会话默认继承这两个商店。

示例里的模型名写作 `gpt-6.2-astra`。请求头要带 `OpenAI-Beta: agents=v1`。这些是页面写下的字，不是我另测的可用性。

### 在会话上覆盖商店

除了在创建代理时配置，也可以在 `POST /v1/agents/sessions` 时覆盖。页面的例子：在会话的 `agent.tools` 里挂上 `history`，并把旅客的订票码写进这一轮输入，好让以后别的会话能搜到。

页面要求：从 `agent.session.created` 事件里保存 `session.id`；在另一会话里搜索订票码之前，先等到 `agent.session.turn.completed`。

也可以只复用其中一样。页面写了三种独立配置：

- 用已有商店：把 `store_id` 设成同项目里那一类商店的 ID。
- 新建商店：挂上工具，但省略 `store_id`；API 会在创建会话时新建一个商店。
- 不要某一类：代理不需要时，就省略 `memory` 或 `history`。

页面给了一个「复用记忆、换一份新历史」的例子：`memory` 带着已有的 `store_id`；`history` 不写 `store_id`，从而开出一份新的历史。从 `agent.session.created` 里读出新的 `history.store_id`，以后要复用这份新历史就存下它。

必须留住的限制：若你覆盖已保存代理的工具列表，就要把想留下的工具全部再写一遍。提供 `agent.tools` 会替换原来的列表，不是做合并。

这些示例会话不带沙箱，并关掉了 Programmatic Tool Calling，好让代理直接调用这两样工具。这是页面的说明，不是我复跑的结果。

### 管理记忆笔记

记忆商店里的笔记，代理和你的应用都能改。代理可以按路径或内容找。你的应用用笔记的 `id` 去取、改、删。

默认情况下，`memory` 工具会提示代理查阅相关笔记，并保存或更新有用信息。你可以在工具上设 `instructions`，告诉它该保存哪些细节、何时更新。自定义说明会替换这一会话的默认记忆指引；新会话若还要同一套指引，要再写一遍。

创建笔记时，指定 `memory_store_id`、`path` 和 `content`。返回的 `id` 留下来，供以后读写删除。列笔记时，列表只返回元数据；`has_more` 为真时，把 `last_id` 当作 `after` 去翻页。真正读正文，要再用笔记 `id` 去取；返回里有 `content` 和当前的 `revision`。

更新时，要把刚读到的 `revision` 作为 `expected_revision` 送回去，避免盖掉并发修改。成功后用新的 `revision` 做下一次编辑或删除。若返回 `409` 或 `503`，先再读一遍，对照商店里的内容和修订号，再决定要不要重试。页面特别写：一次编辑可能在 API 返回 `503` 之前就已经生效。

删除时，把最新 `revision` 作为查询参数 `expected_revision`。

### 浏览会话历史

想让代理以后能搜到某次会话的消息，创建那次会话时就要挂上 `history` 工具。复用同一个历史商店 ID，就能把这些会话放在一起搜。若只要搜一次对话，把会话 ID 写进 `input`，并要求代理用 `session_id` 过滤。

你的应用也可以列出某个历史商店下的会话；`has_more` 为真时，把 `next` 当作 `page`。用会话的 `id` 去取它的消息和工具调用。

### 核对两样工具各自取回了什么

同一轮可以两样都用。页面的例子：应用先往记忆商店写一条「Prefers aisle seats.」；历史商店里已有更早会话留下的巴黎订票码；新会话同时挂上两边，并要求用座位偏好在 12A（靠窗）和 12C（靠过道）里选，再从历史里找出订票码。

回合结束后，列出会话的 items，用 `call_id` 把每次 `function_call` 和对应的 `function_call_output` 对上。`notes.search` 的结果按笔记路径分组，`matches` 里是行号和该行文本。`history.search` 的结果带 `hits`；要看 `ref.session_id` 和 `ref.item_id` 才能定位原文。页面里最终回复选了靠过道的 12C，并引用了 ZX721。

### 管理商店本身

页面末尾给了列表、取回、更新两类商店的路径。更新时若送 `metadata`，要把想留下的键全部带上。删除历史商店后，原来的会话仍可按会话 ID 取到；若要去掉已保存的工作，还要删会话。

## 图解
{: #figure}

下面这张图只画这一页反复强调的一层关系：记忆是带路径和修订号的可改笔记；历史是接到同一商店上的旧会话原文；一轮里两样可以并行取回。它不是原文插图。

<figure class="diagram">
  <svg viewBox="0 0 720 400" width="100%" height="auto" role="img" aria-label="记忆商店存笔记，历史商店存旧会话，代理按工具分别取回">
    <rect x="40" y="30" width="280" height="120" rx="8" fill="none" stroke="currentColor"/>
    <text x="56" y="60" font-size="15" font-family="sans-serif">memory 商店</text>
    <text x="56" y="88" font-size="13" font-family="sans-serif">path + content + revision</text>
    <text x="56" y="116" font-size="13" font-family="sans-serif">应用与代理都可改；更新要带 expected_revision</text>
    <rect x="400" y="30" width="280" height="120" rx="8" fill="none" stroke="currentColor"/>
    <text x="416" y="60" font-size="15" font-family="sans-serif">history 商店</text>
    <text x="416" y="88" font-size="13" font-family="sans-serif">挂上该商店的会话对话</text>
    <text x="416" y="116" font-size="13" font-family="sans-serif">可搜原文；用 session_id / item_id 定位</text>
    <rect x="210" y="200" width="300" height="90" rx="8" fill="none" stroke="currentColor"/>
    <text x="226" y="234" font-size="15" font-family="sans-serif">当前会话里的代理</text>
    <text x="226" y="262" font-size="13" font-family="sans-serif">tools 可继承，也可在会话上覆盖整份列表</text>
    <path d="M180 150 L300 200" fill="none" stroke="currentColor" stroke-width="1.5"/>
    <path d="M540 150 L420 200" fill="none" stroke="currentColor" stroke-width="1.5"/>
    <text x="40" y="350" font-size="13" font-family="sans-serif">一轮可同时 notes.search 与 history.search。用 call_id 核对各自取回了什么。</text>
  </svg>
  <figcaption>原创示意图。只根据上文「记忆笔记可改、历史保留原文、会话可分别挂商店」来画，不是 OpenAI 原文里的插图。订票码 ZX721 和座位偏好是页面示例里的字，不是这张图测出来的。</figcaption>
</figure>

## 对工程实践的意义
{: #practice}

这篇文章对工程实践的意义，是把「跨会话还记得住」收成两个可检查的接口，而不是一个含糊的记忆开关。可迁移的是分工：会改的偏好和流程教训进 `memory`；某一次说过的原话进 `history`。笔记更新要带修订号，避免并发覆盖。会话上的 `agent.tools` 是整表替换，漏写就会把另一样工具弄丢。一轮结束后要按 `call_id` 核对工具输出，不能只看最终自然语言。

另一条必须留住的限制是：这一页写的是 Agents API 的商店与工具形状，不是「把整段上下文永久塞进模型窗口」。删掉历史商店不等于删掉会话本身。自定义 `instructions` 只作用于这一会话的记忆指引。页面示例里的模型名和 Beta 头是文档当时的写法，不能写成任何别的产品默认已经开通。

下面是我写的一个 ESP32 与 OCPP 例子，用来把「可改笔记」和「旧会话原文」放在充电桩联调上。它不是原文的例子。我没有在 Agents API 里跑过，也没有在桩上试过。

若固件仓要把「对照只读的 OCPP 1.6 报文夹具，续跑下一轮核对」做成可跨会话的任务，可以照这两样切开。`memory` 只存可复用的流程笔记，例如「先核对 BootNotification，再核对 StatusNotification；单位用秒」。`history` 挂上那些已经跑过、需要按原文引用的会话，好让新会话能搜到「上一轮报过的真实 status」。会话覆盖工具列表时，两样都要写全。更新笔记时带上刚读到的 `revision`。

<p class="stop">停在这张边界上。这个例子不改固件，不编译，不给充电桩刷写，不打开串口，不让接触器吸合，不远程启动充电，也不向中央系统发送报文。那些是写入、远端和设备操作。真的把记忆商店和历史商店接到桩上，是下一步的本机或试验台执行，不在这一篇的演示里做。</p>

未验证的部分：我没有比较「只靠上下文窗口」和「memory + history 两商店」哪一个更能先保住这只桩的联调结论。页面示例里的座位偏好和订票码是文档自己的字，不能写成这只桩已经写入的记忆。充电桩固件仓会不会同样有效，这一篇没有写。
