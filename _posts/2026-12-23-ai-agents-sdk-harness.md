---
layout: post
title: 套具与算力拆开，沙箱可以换
date: 2026-12-23 08:00:00 +0800
category: ai
tags:
  - AI 工程图解
---

OpenAI 把 Agents SDK 收成更贴近模型工作方式的套具：可配置记忆、沙箱感知编排、类 Codex 的文件系统工具，并把执行放到可控沙箱里。难处不在再包一层 API，而在把「代理回路」和「算力环境」拆开记账。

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

文章标题是 *The next evolution of the Agents SDK*。作者署名为 OpenAI。发布日期是 2026 年 4 月 15 日。官方页是 <https://openai.com/index/the-next-evolution-of-the-agents-sdk/>。本篇不转载页内截图与代码块里的样例输出。

全文要解决的问题是：开发者要做能检查文件、跑命令、改代码、并在可控沙箱里撑住长任务的代理；现有路径各有代价——模型无关框架灵活但吃不满前沿模型能力，厂商 SDK 更贴近模型却常看不清套具，托管代理 API 省部署却限制跑在哪、怎么碰敏感数据。这篇给出的方向是：一套模型原生（model-native）套具，加上原生沙箱执行。

这篇值得读，是因为它没有停在「又发了一版 SDK」。它把套具里新增了什么原语、沙箱与 Manifest 怎样描述工作区、为什么要把套具和算力拆开，以及定价与语言支持边界，都按顺序写清。页上的客户引语与示例代码，本篇只作结构说明，不复测。

用户没有提供全文。下面按我打开的这一页，依原文顺序做详细转述。短句里的专名保留原文写法。不是逐段完整翻译。

我把这篇和本栏已读几篇放在一起时的读法，先标在这里：2026 年 12 月 6 日写过沙箱收文件和网络；12 月 17 日写过 Agents API 的套具与沙箱分工；12 月 22 日写过 Codex App Server 把同一套套具接到多种界面。这一页谈的是 Agents SDK 这一层怎样把套具做强、并把执行收到原生沙箱。这是我的对照，不是他们这篇的主张。

## 按原文顺序拆解
{: #reading}

### 这篇要给开发者什么

作者开篇写：更新后的 Agents SDK，帮助开发者构建能检查文件、跑命令、编辑代码，并在可控沙箱环境里做长程任务的代理。他们引入新能力，给开发者标准化、容易上手、又按 OpenAI 模型正确建好的基础设施：一套模型原生套具，让代理在计算机上跨文件与工具工作；再加上原生沙箱执行，让这类工作能安全跑。

页上给出一段 Python 示例：用 `SandboxAgent`、`Manifest` 与 `UnixLocalSandboxClient`，把一份本地「数据室」目录挂进沙箱，指示模型只根据 `data/` 里的文件作答并引用文件名。本篇不复述示例表里的数字，也不把这段代码说成已在用户机器上跑过。

作者接着写动机：开发者需要的不只是最好的模型，还需要能支撑代理如何检查文件、跑命令、写代码、并跨许多步骤继续工作的系统。今天已有系统各有取舍：模型无关框架灵活，但未充分利用前沿模型能力；模型提供方 SDK 可以更贴近模型，却常缺少对套具的足够可见性；托管代理 API 能简化部署，却约束代理跑在哪里、以及如何访问敏感数据。

页上还放了若干试用客户的评价。那些句子是客户说法，不是我复测的结论；本篇不展开转述。

### 更强的代理回路套具

作者写：今天的发布里，Agents SDK 的套具对处理文档、文件与系统的代理变得更有能力。它现在有可配置记忆、沙箱感知编排、类 Codex 的文件系统工具，以及对前沿代理系统里常见原语的标准化集成。

这些原语包括：经 MCP 的工具使用、经 skills 的渐进披露、经 `AGENTS.md` 的自定义指令、用 shell 工具执行代码、用 apply patch 工具改文件，以及更多。套具会继续纳入新的代理模式与原语，好让开发者少花时间在核心基础设施更新上，多花时间在让代理有用的领域逻辑上。

作者还写：套具通过把执行对齐到这些模型表现最好的方式，帮助开发者解锁更多前沿模型能力。这让代理更贴近模型的自然工作模式，在复杂任务上提高可靠性与表现——尤其当工作是长跑的，或要在多样工具与系统之间协调时。

同时，他们意识到每个产品很少正好套进一个模具。Agents SDK 按「易用又灵活」来设计：工具使用、记忆与沙箱环境都可以接到自己的栈上。

### 原生沙箱执行

更新后的 Agents SDK 原生支持沙箱执行，因此代理可以在可控计算机环境里跑，并带上任务所需的文件、工具与依赖。许多有用的代理需要能读写文件、装依赖、跑代码、并安全用工具的工作区；原生沙箱支持把这一层执行交给开箱即用的能力，而不强迫开发者自己拼。

开发者可以自带沙箱，也可以用内建支持：Blaxel、Cloudflare、Daytona、E2B、Modal、Runloop、Vercel。为了让环境跨提供方可移植，SDK 还引入 Manifest 抽象来描述代理工作区。开发者可以挂本地文件、定义输出目录，并从 AWS S3、Google Cloud Storage、Azure Blob Storage、Cloudflare R2 等存储把数据带进来。

作者写：这样从本地原型到生产部署，都有一致方式塑造代理环境；也给模型一个可预期的工作区——输入在哪、输出写到哪、长任务里怎样保持条理。

### 套具与算力拆开：安全、耐久、可扩

作者写：代理系统应按假定会有提示注入与数据外泄企图来设计。把套具和算力拆开，有助于把凭证留在模型生成代码执行的环境之外。

它也支持耐久执行。当代理状态外置时，丢掉一个沙箱容器不等于丢掉这一次运行。借助内建快照与再水化（rehydration），Agents SDK 可以在新容器里恢复代理状态，并从上次检查点继续——若原环境失败或过期。

最后，它让代理更可扩展。一次运行可以用一个或多个沙箱，只在需要时唤起沙箱，把子代理路由到隔离环境，并跨容器并行以加快执行。

### 定价、可用性与下一步

这些新 Agents SDK 能力对所有客户经 API 普遍可用，按标准 API 定价，依据 token 与工具使用计费。

作者收束：他们会继续扩展开发者能用 SDK 建什么，让更有能力的代理更容易带进生产、少写自定义基础设施，同时保留接到自有环境所需的灵活与控制。新套具与沙箱能力先在 Python 推出，TypeScript 支持计划在后续发布。他们还在把更多代理能力——包括 code mode 与子代理——带到 Python 与 TypeScript。此外，他们希望逐步把更广的代理生态接起来：更多沙箱提供方、更多集成，以及更多把 SDK 插进已有工具与系统的方式。

## 图解
{: #figure}

<figure class="diagram">
  <svg viewBox="0 0 720 400" width="100%" height="auto" role="img" aria-label="Agents SDK 套具与沙箱算力拆开">
    <rect x="40" y="40" width="280" height="140" rx="8" fill="none" stroke="currentColor"/>
    <text x="56" y="72" font-size="15" font-family="sans-serif">Agents SDK 套具</text>
    <text x="56" y="96" font-size="13" font-family="sans-serif">记忆 · MCP · skills · AGENTS.md</text>
    <text x="56" y="120" font-size="13" font-family="sans-serif">shell · apply patch · 编排</text>
    <text x="56" y="144" font-size="13" font-family="sans-serif">状态可外置、可快照</text>
    <rect x="400" y="40" width="280" height="140" rx="8" fill="none" stroke="currentColor"/>
    <text x="416" y="72" font-size="15" font-family="sans-serif">沙箱算力</text>
    <text x="416" y="96" font-size="13" font-family="sans-serif">自带或内建提供方</text>
    <text x="416" y="120" font-size="13" font-family="sans-serif">Manifest 描述工作区</text>
    <text x="416" y="144" font-size="13" font-family="sans-serif">坏掉可换，检查点续跑</text>
    <path d="M320 110 L400 110" fill="none" stroke="currentColor" stroke-width="1.5"/>
    <text x="330" y="100" font-size="12" font-family="sans-serif">调用</text>
    <rect x="160" y="240" width="400" height="100" rx="8" fill="none" stroke="currentColor"/>
    <text x="176" y="276" font-size="15" font-family="sans-serif">设计假设</text>
    <text x="176" y="300" font-size="13" font-family="sans-serif">凭证不进执行环境 · 注入与外泄要想定</text>
    <text x="176" y="324" font-size="13" font-family="sans-serif">一跑可多沙箱 · 子代理可隔离</text>
  </svg>
  <figcaption>原创示意图。只根据上文「套具层」与「沙箱算力层」拆开、状态外置可续跑来画，不是 OpenAI 原文里的插图。</figcaption>
</figure>

## 对工程实践的意义
{: #practice}

这篇对工程实践的具体意义，在于把「代理怎样想下一步」和「代码实际在哪台机器上跑」分开记账。套具侧收记忆、工具原语与编排；算力侧用 Manifest 固定输入输出边界，坏掉可以换容器而不丢检查点。只把一切塞进同一进程，凭证与模型生成代码会挤在一起；只托管、不外置状态，容器一过期整次运行就断。

适合时的 Agent / 设备例子（标明：这是我的类比，不是原文案例）。做 ESP32 上的 OCPP 充电桩运维代理时，若把「读桩状态、写配置、审批」的回路和「真连现场设备」绑死在同一台值班机上，机器一换会话就丢。更贴近这篇的做法是：套具侧保留只读探测与审批停点；真连现场的那一段放进可替换的沙箱或隔离执行环境，用 Manifest 写清允许挂哪些日志目录、输出写到哪。写配置、远端动作前仍要标停点，例子默认只读或模拟。

保留页上的限制：这篇写的是 OpenAI 对自己 Agents SDK 更新的产品说明与设计选择，不是宣称所有沙箱提供方已经覆盖同一表面积，也不是给出可在用户机器上复现的性能测试。Python 先发、TypeScript 后到、code mode 与子代理仍在路上，都是作者页上的说法与路线图。
