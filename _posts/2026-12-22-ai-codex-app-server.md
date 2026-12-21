---
layout: post
title: 同一套套具，靠 App Server 接到各处界面
date: 2026-12-22 08:00:00 +0800
category: ai
tags:
  - AI 工程图解
---

OpenAI 把 Codex 的代理回路收进一套共用套具，再用 App Server 用双向 JSON-RPC 接到网页、CLI、IDE 和桌面端。难处不在再写一轮代理，而在让多种界面共用同一条事件流。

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

文章标题是 *Unlocking the Codex harness: how we built the App Server*。作者署名 Celia Chen，Member of the Technical Staff。发布日期是 2026 年 2 月 4 日。官方页是 <https://openai.com/index/unlocking-the-codex-harness/>。本篇不转载页内截图。

全文要解决的问题是：Codex 已经出现在网页、CLI、IDE 扩展和新的 macOS 应用上；底下要共用同一套 Codex 套具（harness，这里指代理回路和支持逻辑），又要让不同客户端都能驱动探索仓库、流式进度、审批和 diff。作者把关键接头写成 Codex App Server：一套面向客户端的双向 JSON-RPC API。

这篇值得读，是因为它没有停在「又多了一个集成入口」。它把套具里有什么、App Server 进程怎么拆、会话原语 Item / Turn / Thread 怎样对齐生命周期、本地 IDE、网页运行时和 TUI 三种接入方式差在哪里，以及何时该用 App Server、何时改用 MCP、Exec 或 SDK，都按顺序写清。协议版本、能力协商和审批暂停，都是页上给出的设计选择，不是我复测的数。

用户没有提供全文。下面按我打开的这一页，依原文顺序做详细转述。短句里的专名保留原文写法。不是逐段完整翻译。

我把这篇和本栏已读几篇放在一起时的读法，先标在这里：2026 年 12 月 3 日写过代理回路一次只推进一轮；12 月 6 日写过沙箱收文件和网络；12 月 17 日写过 Agents API 的套具与沙箱分工。这一页谈的是把已有 Codex 套具暴露成稳定客户端协议，不是另写一套长跑编排。这是我的对照，不是他们这篇的主张。

## 按原文顺序拆解
{: #reading}

### App Server 从哪来，要解决什么

作者写：OpenAI 的编码代理 Codex 存在于多种界面：网页应用、CLI、IDE 扩展，以及新的 Codex macOS 应用。底下都由同一套 Codex 套具驱动——也就是支撑所有 Codex 体验的代理回路与逻辑。把它们连起来的关键一环，是 Codex App Server：面向客户端、双向的 JSON-RPC API。脚注说明他们用的是一种「JSON-RPC lite」变体：保留请求 / 响应 / 通知形状，省略 `"jsonrpc": "2.0"` 头，并以 JSONL over stdio 成帧，而不是严格的 JSON-RPC 2.0。

页上说，这篇会介绍 App Server，分享迄今为止把 Codex 能力接到产品里的做法，覆盖架构、协议、与不同 Codex 界面的集成，以及如何把它做成代码审查、SRE 代理或编码助手一类角色。

作者回溯起源。起初 App Server 是为了在不同产品间复用 Codex 套具，后来才长成标准协议。Codex CLI 起先是终端用户界面（TUI）。做 VS Code 扩展时，他们需要同一套套具，好从 IDE UI 驱动同一条代理回路，而不用重写。那意味着要支持比请求 / 响应更丰富的交互：探索工作区、流式输出推理进度、发出 diff。他们先试过把 Codex 暴露成 MCP 服务器，但要在 VS Code 里维持说得通的 MCP 语义很难。于是引入一套镜像 TUI 回路的 JSON-RPC 协议，成了 App Server 非正式的第一版。当时并不预期别的客户端会依赖它，所以没按稳定 API 来设计。

随后几个月，内部团队和外部合作方想把同一套套具嵌进自己的产品。例如 JetBrains 和 Xcode 想要 IDE 级体验，Codex 桌面应用需要并行编排许多 Codex 代理。这些需求推动他们做成平台面：自家产品和合作方集成都能长期依赖；要容易接入，也要向后兼容，好在不打断现有客户端的前提下演进协议。

### 套具里面有什么，App Server 怎样露出

作者先回到 Codex 套具。上一篇 Codex 博客拆过用户、模型、工具之间的核心代理回路。那是套具的核心逻辑，但完整代理体验还有更多：

1. 线程生命周期与持久化。线程（thread）是用户与代理之间的一次 Codex 对话。Codex 创建、恢复、分叉、归档线程，并持久化事件历史，好让客户端重连后仍能画出一致时间线。
2. 配置与鉴权。Codex 加载配置、管理默认值，并跑「Sign in with ChatGPT」一类鉴权流程，含凭证状态。
3. 工具执行与扩展。Codex 在沙箱里执行 shell / 文件工具，并接入 MCP 服务器和技能（skills），让它们在一致的策略模型下进入代理回路。

这些代理逻辑，包括核心代理回路，都住在 Codex CLI 代码库里叫「Codex core」的部分。Codex core 既是存放全部代理代码的库，也是可拉起的运行时：跑代理回路，并管理一个 Codex 线程的持久化。

套具要对客户端可用，就轮到 App Server。它既是客户端与服务器之间的 JSON-RPC 协议，也是托管 Codex core 线程的长活进程。页上的架构说明里，一个 App Server 进程有四块：stdio reader、Codex message processor、thread manager，以及 core threads。thread manager 为每个线程拉起一个 core session；Codex message processor 再直接与各 core session 通信，提交客户端请求并接收更新。

一次客户端请求可以变成许多事件更新；正是这些细事件，才撑得起建在 App Server 上的丰富 UI。stdio reader 与 Codex message processor 充当翻译层：把客户端 JSON-RPC 请求译成 Codex core 操作，监听 core 的内部事件流，再把低层事件收成一小套稳定、面向 UI 的 JSON-RPC 通知。

协议是全双向的。典型线程里，一次客户端请求对应许多服务器通知。此外，代理需要输入——例如审批——时，服务器可以主动发起请求，并暂停这一回合，直到客户端回复。

### 会话原语：Item、Turn、Thread

作者写：为代理回路设计 API 很难，因为用户与代理的交互不是简单请求 / 响应。一次用户请求会展开成结构化动作序列，客户端必须忠实呈现：用户输入、代理增量进度、中途产物（例如 diff）。为了让这条交互流容易接入、并在不同 UI 上站得住，他们落到三个核心原语，边界和生命周期都写清楚：

1. Item：Codex 里输入 / 输出的原子单位。类型化（用户消息、代理消息、工具执行、审批请求、diff 等），并有显式生命周期：`item/started` 开始；流式类型可有可选的 `item/*/delta`；`item/completed` 以终态载荷收尾。客户端可以在 started 立刻开画，在 delta 上流式更新，在 completed 定稿。
2. Turn：由用户输入发起的一单位代理工作。客户端提交输入时开始（例如「跑测试并总结失败」），代理为该输入产出完毕时结束。一个 turn 含一串 item，表示中间步骤与输出。
3. Thread：用户与代理之间持续 Codex 会话的持久容器。它含多个 turn。线程可创建、恢复、分叉、归档；历史持久化，好让客户端重连后画出一致时间线。

页上接着用简化对话说明：先做 `initialize` 握手——客户端必须在任何其他方法之前发一次 `initialize`，服务器用响应确认。这样服务器可以宣告能力，双方在真正干活前就协议版本、功能开关和默认值达成一致。作者给出 VS Code 扩展一侧的示例载荷，以及服务器返回的 userAgent 一类结果。

客户端新建请求时，先创建 thread，再创建 turn。服务器回 `thread/started`、`turn/started` 等进度通知，并把登记为 item 的输入（例如用户消息）发回。工具调用也作为 item 回给客户端。服务器还可能在跑某个动作前发服务器请求，要求客户端审批；审批会暂停 turn，直到客户端回「allow」或「deny」。最后服务器发代理消息，并以 `turn/completed` 结束。代理消息的 delta 事件会把消息片段流式送回，直到 `item/completed` 定稿。

页上提醒：图里的消息为可读性做了简化。若要看完整 turn 的 JSON，可在 Codex CLI 仓库跑测试客户端：`codex debug app-server send-message-v2 "run tests and summarize failures"`。

### 三种客户端怎样接，以及选哪条协议

作者分三种模式：本地应用与 IDE、Codex 网页运行时、TUI。三者运输层都是 JSON-RPC over stdio（JSONL）。JSON-RPC 让人用所选语言写客户端绑定。Codex 界面与合作方集成已用 Go、Python、TypeScript、Swift、Kotlin 等实现 App Server 客户端。TypeScript 可从 Rust 协议生成定义：`codex app-server generate-ts`。其他语言可生成 JSON Schema 包，再喂进各自的代码生成器。

本地客户端通常捆绑或拉取平台相关的 App Server 二进制，把它作为长活子进程拉起，并保持双向 stdio 通道。VS Code 扩展与 Desktop App 的发布物里含平台相关 Codex 二进制，并钉在已测版本上，好让客户端总是跑验证过的那一版。有些合作方（如 Xcode）发版周期更慢：客户端保持稳定，需要时指向更新的 App Server 二进制，从而在不等客户端发版的情况下吃到服务端改进（例如更好的自动压缩或新配置键）。App Server 的 JSON-RPC 面按向后兼容设计，旧客户端可以安全对接新服务器。

Codex Web 也用同一套套具，但跑在容器里。worker 预备带检出工作区的容器，在容器内拉起 App Server 二进制，并维持长活 JSON-RPC over stdio 通道。脚注说：这里的「stdio」指容器内 App Server 的 stdin/stdout；托管布置里，这些流常经持久网络连接（例如类 WebSocket）隧道到容器运行时，所以行为像 stdio，即使不是本机管道。浏览器里的网页应用经 HTTP 与 SSE 与 Codex 后端说话，流式接收 worker 产出的任务事件。这样浏览器侧 UI 保持轻量，桌面与网页仍共用一致运行时。网页会话短暂（标签关掉、网络断），不能当长任务的真相源；把状态和进度留在服务器，标签消失后工作仍可继续。流式协议与已存线程会话，让新会话能重连、接上进度、追上状态，而不必在客户端重建。

历史上 TUI 是「原生」客户端：与代理回路同进程，直接谈 Rust core 类型，而不是 app-server 协议。早期迭代快，也让 TUI 成了特例。现在有了 App Server，他们计划把 TUI 改造成与其他客户端一样：拉起 App Server 子进程，用 JSON-RPC over stdio 说话，渲染同一套流式事件与审批。这会打开「TUI 接到远端机器上的 Codex 服务器」一类工作流：代理靠近算力，笔记本休眠或断线也能继续，本地仍有实时更新与控制。

页上比较几条接入路径。默认建议客户端用 Codex App Server。也可用 `codex mcp-server`，适合已有 MCP 工作流、想把 Codex 当可调用工具；代价是只能拿到 MCP 暴露的那一层，依赖更丰富会话语义（例如 diff 更新）的交互可能对不齐。跨提供商代理套具协议适合想用一套抽象协调多代理；代价常是收敛到能力交集，丰富交互更难表示。选 App Server，是想把完整 Codex 套具暴露成稳定、面向 UI 的事件流，并带上 Sign in with ChatGPT、模型发现、配置管理等；主要成本是集成工作，要在所选语言里做 JSON-RPC 绑定。实践里，许多团队把 JSON schema 与文档交给 Codex，很快就做出可工作的集成。

其他嵌入方式：Codex Exec 是轻量、可脚本化的 CLI 模式，适合一次性任务与 CI：一条命令非交互跑完，流式结构化输出，并以明确成功或失败退出。Codex SDK 是 TypeScript 库，适合在应用内以原生库接口程序化控制本地 Codex 代理，而不另做 JSON-RPC 客户端；它比 App Server 早发，目前语言与表面积更小。若有开发者兴趣，他们可能再加包装 App Server 协议的 SDK。

### 往前走

作者收束：这篇分享了他们如何接近为与代理交互设计新标准，以及如何把 Codex 套具变成稳定、面向客户端的协议。App Server 露出 Codex core，让客户端驱动完整代理回路，并支撑 TUI、本地 IDE 集成与网页运行时。源码在 Codex CLI 开源仓库。欢迎反馈与功能请求。致谢 Michael Bolin、Owen Lin、Eric Traut、Rasmus Rygaard，以及整个 Codex 团队。

## 图解
{: #figure}

<figure class="diagram">
  <svg viewBox="0 0 720 420" width="100%" height="auto" role="img" aria-label="多种客户端经 App Server 接到同一套 Codex 套具">
    <rect x="40" y="24" width="200" height="72" rx="8" fill="none" stroke="currentColor"/>
    <text x="56" y="56" font-size="15" font-family="sans-serif">本地 IDE / 桌面</text>
    <text x="56" y="76" font-size="13" font-family="sans-serif">子进程 + stdio</text>
    <rect x="260" y="24" width="200" height="72" rx="8" fill="none" stroke="currentColor"/>
    <text x="276" y="56" font-size="15" font-family="sans-serif">Codex Web</text>
    <text x="276" y="76" font-size="13" font-family="sans-serif">容器内 App Server</text>
    <rect x="480" y="24" width="200" height="72" rx="8" fill="none" stroke="currentColor"/>
    <text x="496" y="56" font-size="15" font-family="sans-serif">TUI / CLI</text>
    <text x="496" y="76" font-size="13" font-family="sans-serif">计划也改走协议</text>
    <rect x="160" y="140" width="400" height="100" rx="8" fill="none" stroke="currentColor"/>
    <text x="176" y="172" font-size="15" font-family="sans-serif">Codex App Server</text>
    <text x="176" y="196" font-size="13" font-family="sans-serif">双向 JSON-RPC：请求、通知、审批回问</text>
    <text x="176" y="220" font-size="13" font-family="sans-serif">Item / Turn / Thread 生命周期</text>
    <rect x="160" y="280" width="400" height="100" rx="8" fill="none" stroke="currentColor"/>
    <text x="176" y="312" font-size="15" font-family="sans-serif">Codex core（套具）</text>
    <text x="176" y="336" font-size="13" font-family="sans-serif">代理回路 · 线程持久化 · 配置鉴权</text>
    <text x="176" y="360" font-size="13" font-family="sans-serif">沙箱工具 · MCP · skills</text>
    <path d="M140 96 L280 140" fill="none" stroke="currentColor" stroke-width="1.5"/>
    <path d="M360 96 L360 140" fill="none" stroke="currentColor" stroke-width="1.5"/>
    <path d="M580 96 L440 140" fill="none" stroke="currentColor" stroke-width="1.5"/>
    <path d="M360 240 L360 280" fill="none" stroke="currentColor" stroke-width="1.5"/>
  </svg>
  <figcaption>原创示意图。只根据上文「多客户端 → App Server 协议面 → Codex core 套具」来画，不是 OpenAI 原文里的插图。</figcaption>
</figure>

## 对工程实践的意义
{: #practice}

这篇对工程实践的具体意义，在于把「代理回路本身」和「让多种界面共用同一条回路」拆开记账。前者可以先在 CLI 里长成；后者要协议、生命周期原语、向后兼容和审批暂停。只做一次 MCP 暴露，往往会丢 diff、流式 item 和服务器主动回问；只在网页标签里堆状态，标签一关长任务就断。

适合时的 Agent / 设备例子（标明：这是我的类比，不是原文案例）。做 ESP32 上的 OCPP 充电桩运维代理时，若现场平板、网页后台和值班 CLI 各自重写一套「读桩状态 → 下发诊断 → 等人审批再写配置」的回路，三处会分叉出三套审批与进度语义。更贴近这篇的做法是：把只读探测、写配置、审批停点收进同一套套具；各界面只做 App Server 一类客户端，消费同一条 Item / Turn 事件流。写配置、远端动作前仍要标停点，例子默认只读或模拟。

保留页上的限制：这篇写的是 OpenAI 对自己 App Server 的设计说明与集成建议，不是宣称所有第三方 IDE 已经完整覆盖同一表面积，也不是给出可在用户机器上复现的性能测试。initialize 握手、审批暂停、向后兼容，都是作者页上的说法与设计。
