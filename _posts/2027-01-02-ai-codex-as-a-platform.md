---
layout: post
title: 把代理嵌进现有产品，不要人人都挤进通用聊天框
date: 2027-01-02 08:00:00 +0800
category: ai
tags:
  - AI 工程图解
---

OpenAI 开发者博客写：大家熟悉的 Codex App、CLI 与 IDE 扩展，只是同一套开源 harness 的几种用法；真正可复用的是代理循环。把代理嵌进已有仪表盘、审批流与业务记录，而不是逼每个团队都搬进通用聊天框。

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

文章标题是 *Codex as a platform: build on the open agent harness*。作者署名是 Nicolas Bonamy 与 Derrick Choi。页面标注日期是 2026 年 8 月 19 日，栏目是 Codex。官方页是 <https://developers.openai.com/blog/codex-as-a-platform>。本篇不转载页内 Relay 样例的完整界面截图与专有配置。

全文要解决的问题是：多数人只通过 App、命令行界面（CLI，Command-Line Interface）或 IDE 扩展认识 Codex；但这些只是同一底层系统的几种用法。开源的 Codex harness（套具，也就是包住模型、负责上下文、工具、边界与审批的那一层执行系统）才是共用部分。作者主张：不要逼每个团队把工作搬进通用编程助手；可以把代理带进已经按真实工作设计的软件里——工程流程、运维仪表盘、安全调查、客服控制台，或某一专门团队的内部应用。

这篇值得读，是因为它没有停在「再做一个带 Logo 的聊天窗」。它按顺序写清：什么叫可复用的代理循环；开源 harness 让开发者控制界面、上下文与工具、运行边界；怎样在 `codex exec`、官方 SDK 与 Codex app-server 之间选型；为什么产品应围着既有工作流建；Relay 样例怎样把业务 MCP 工具与人批写动作接上；以及公开落地里已经出现的几类用法。页上的产品名、样例数据与第三方数字是作者给出的产品叙事，本篇只转述，不复测。

用户没有提供全文。下面按我打开的这一页，依原文顺序做详细转述。短句里的专名保留原文写法。不是逐段完整翻译。

我把这篇和本栏已读几篇放在一起时的读法，先标在这里：2026 年 12 月 30 日写过 Codex 应用指挥台；12 月 31 日写过生产监控里用 Codex 拢证据；2027 年 1 月 1 日写过安全审查怎样先种进仓库再嵌进流水线。这一页谈的是：同一套开源 harness 怎样当平台，让应用继续拥有界面、记录与审批，而代理只提供循环本身。这是我的对照，不是他们这篇的主张。不要把 1 月 1 日那篇「威胁模型—Security Review」整页补进本篇，除非本页自己写到。

## 按原文顺序拆解
{: #reading}

### 大家熟悉的入口，只是同一套系统的几种用法

作者开篇写：多数人通过 App、CLI 或 IDE 扩展认识 Codex；这些体验重要，但只是同一底层系统的几种用法。开源 Codex harness 驱动这些体验：它帮助模型收集上下文、推理任务、使用工具、在配置的边界内运行、请求审批，并把工作接着往前带。

作者接着写：这改变了开发者能建什么。与其让每个团队都把工作搬进通用编程助手，不如把代理带进围绕真实工作设计的软件：工程流程、运维仪表盘、安全调查、客服控制台，或某一专门团队的内部应用。

### 可复用的部分是代理循环

作者写：一个有能力的代理，不只是提示词加模型回复。它需要理解任务、长时间维持上下文、检查相关信息、调用工具、暴露进度、处理失败、必要时请求人批，并返回有用结果。围着这些转的执行系统，就是 harness。

作者给了一个数字：在 ARC-AGI-3 上，保留推理与上下文压缩（context compaction，把仍要用的上下文压短、好接着跑）把 GPT-5.6 Sol 的分数从 13.3% 提到 38.3%，同时把输出令牌减到约六分之一。这是作者页上的评测叙事，不是对本站仓库的保证。

作者写：他们建的 Codex harness 管理会话状态、流式执行、工具使用、沙箱与审批策略，并跨回合把工作接着带。Codex app-server 用文档化的客户端协议暴露这些能力：应用可以创建线程、启动回合、接收事件、处理审批请求。若你在建需要代理的软件，可以从 Codex 起步，而不是另发明一套运行时，再决定外围应用该拥有什么。

### 开源 harness：界面、上下文、边界仍归产品

作者写：因为 harness 开源，你可以检查应用与模型之间那一层，理解它怎样表现，并按产品去改集成。这让开发者控制三块：界面——团队可保留既有仪表盘、编辑器、队列、地图、记录与审批流，而不必把每次交互都塞进通用聊天窗；上下文与工具——应用可暴露某一工作流真正需要的系统、文档、数据与动作，包括应用自有的 MCP 服务；运行边界——宿主应用决定代理在哪里跑、能碰哪些文件或工具、哪些动作要审批、怎样观察过程、结果怎样回到系统记录。

作者写：他们发布 Codex CLI、app-server 与官方 Codex SDK 为开源组件；开源组件指南列出各自位置。开源层是 harness 与集成面；模型访问与托管服务仍分开。

### 选型：`codex exec`、SDK、app-server

作者写：建在 Codex 上，不必每种用例都用同一种集成。脚本、CI 任务或一次性后台任务，可用 `codex exec` 跑有界代理工作流并返回结构化输出。应用代码若要启动、恢复或流式接收 Codex 任务，官方 Codex SDK 提供直接的程序接口。代理若已成为产品本身的一部分，用 Codex app-server：应用连到本地 Codex 进程，保持会话打开，流式接收事件，中断工作，暴露工具，并回应审批请求。SDK 简化常见程序化工作流；app-server 给产品团队对生命周期与用户体验的直接控制。

### 围着工作流建：Relay 样例与公开落地

作者写：最有意思的机会，不是用另一个 Logo 复刻 Codex 应用，而是建能反映特定人或团队已经怎样工作的软件。安全分析师可能要调查队列、近期告警、受影响服务，以及开修复工单前的审批；支持工程师可能要账户历史、产品日志、内部文档与草稿回复；产品团队可能要一块任务板，把工单移到就绪态就开始有范围的实现工作流。每种例子里，界面本身是体验的一部分：它告诉代理用户在看什么，给对的工具，并给人一个地方审接下来发生什么。

作者用 Figure 1 说明：你的应用拥有产品上下文、业务规则与工具；Codex app-server 提供代理循环与沙箱执行。

作者写他们建了 Relay：一个建在 Codex app-server 上的样例运维应用。它把代理放在虚构的货运仪表盘旁边，接到应用自有的 MCP 工具，并要求在改订货运前必须人批。用户不是从空白提示词起步：选一票货，点「Compare recovery」一类动作；应用提供相关上下文，Codex 取最新样例运营数据，代理解释可选方案，任何有后果的写入都要审批。工具改底层记录后，应用刷新业务视图。harness 管代理循环、会话状态、流式活动与工具交互；产品继续拥有仪表盘、记录与控件。Relay 用虚构种子数据，但集成模式可推广到事件响应、账户运营、研究工作流等。

作者后半列了公开落地：GitHub 与 JetBrains 把 Codex 带进既有 IDE 流程；Cisco 在 Cisco Cloud Control 的 App Builder 里用 Codex SDK；Thrive Holdings 与 Crete 在报税准备流程里用 Codex，并纳入从业者反馈——页上写试点处理了约 7000 份申报，准备时间约减三分之一。作者写：这些例子不限于工程；同一模式也可用于支持、运营、安全、销售与市场。收束句写：许多工作的关键上下文，落在仪表盘、时间线、地图、文档或系统记录里；机会不是用通用聊天框替换那些界面，而是让它们更有能力——给一个能理解工作、查对上下文、提出下一步、并在批准后执行的代理。若要动手，先从开源 Codex 仓库开始，再按产品选 `codex exec`、SDK 或 app-server。

## 图解
{: #figure}

<figure class="diagram">
  <svg viewBox="0 0 720 500" width="100%" height="auto" role="img" aria-label="产品拥有界面与审批，Codex harness 提供代理循环">
    <rect x="40" y="24" width="640" height="88" rx="8" fill="none" stroke="currentColor"/>
    <text x="56" y="54" font-size="15" font-family="sans-serif">你的应用（继续拥有）</text>
    <text x="56" y="78" font-size="13" font-family="sans-serif">仪表盘 / 队列 / 记录 · 业务规则 · 应用自有 MCP 工具</text>
    <text x="56" y="100" font-size="13" font-family="sans-serif">审批控件 · 结果写回系统记录</text>
    <rect x="40" y="132" width="200" height="150" rx="8" fill="none" stroke="currentColor"/>
    <text x="56" y="164" font-size="15" font-family="sans-serif">1. codex exec</text>
    <text x="56" y="192" font-size="13" font-family="sans-serif">脚本 / CI / 后台</text>
    <text x="56" y="218" font-size="13" font-family="sans-serif">有界工作流</text>
    <text x="56" y="244" font-size="13" font-family="sans-serif">结构化输出</text>
    <rect x="260" y="132" width="200" height="150" rx="8" fill="none" stroke="currentColor"/>
    <text x="276" y="164" font-size="15" font-family="sans-serif">2. Codex SDK</text>
    <text x="276" y="192" font-size="13" font-family="sans-serif">程序化启停与流式</text>
    <text x="276" y="218" font-size="13" font-family="sans-serif">常见工作流更省事</text>
    <text x="276" y="244" font-size="13" font-family="sans-serif">嵌入应用代码</text>
    <rect x="480" y="132" width="200" height="150" rx="8" fill="none" stroke="currentColor"/>
    <text x="496" y="164" font-size="15" font-family="sans-serif">3. app-server</text>
    <text x="496" y="192" font-size="13" font-family="sans-serif">代理成了产品一部分</text>
    <text x="496" y="218" font-size="13" font-family="sans-serif">会话、事件、中断</text>
    <text x="496" y="244" font-size="13" font-family="sans-serif">工具与审批回调</text>
    <rect x="40" y="304" width="640" height="72" rx="8" fill="none" stroke="currentColor"/>
    <text x="56" y="334" font-size="15" font-family="sans-serif">开源 harness：会话状态 · 工具 · 沙箱与审批 · 跨回合接续</text>
    <text x="56" y="358" font-size="13" font-family="sans-serif">模型访问与托管服务仍分开；开源的是套具与集成面</text>
    <rect x="40" y="396" width="640" height="80" rx="8" fill="none" stroke="currentColor"/>
    <text x="56" y="428" font-size="15" font-family="sans-serif">限制：不是换皮聊天窗；有后果的写入仍要产品侧人批</text>
    <text x="56" y="454" font-size="13" font-family="sans-serif">Relay 是虚构样例；第三方试点数字是作者页上的说法</text>
  </svg>
  <figcaption>原创示意图。只根据上文「产品拥有界面与审批 → 三种集成层 → harness 提供循环」来画，不是 OpenAI 原文里的插图。</figcaption>
</figure>

## 对工程实践的意义
{: #practice}

这篇对工程实践的具体意义，在于把「再做一个通用代理聊天窗」改成「先认清可复用的是代理循环，再让产品继续拥有界面、上下文、工具与审批」。选型也写清了：一次性或 CI 用 `codex exec`；程序化嵌入用 SDK；代理已是产品面再用 app-server。开源不等于模型与托管都免费开放；作者把 harness 与模型访问拆开写。

适合时的 Agent / 设备例子（标明：这是我的类比，不是原文案例）。做 ESP32 上的 OCPP 充电桩场站运维台时，更贴近这篇的做法是：场站仪表盘继续显示桩状态、会话与计费告警；旁边嵌一个 Codex app-server 会话，用应用自有 MCP 工具只读拉取桩日志与告警；「Compare recovery」一类动作由面板提供上下文，而不是让运维从空白提示词起步；改计费、远程重启或推固件这类有后果的写入，必须先过人批。写入远端设备、改计费或推正式固件前仍要标停点，例子默认只读或模拟。

保留页上的限制：演示栈是 Codex harness、SDK 与 app-server，不是你场站的保证；Relay 用虚构数据；页上的第三方试点数字本篇不复测；没有把审批与系统记录留在产品侧，就不能把「已经嵌进仪表盘」读成「已经可以无人看守地改生产」。本篇不把页内完整命令与专有界面整页抄出。
