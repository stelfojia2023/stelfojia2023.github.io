---
layout: post
title: 工具先搜再装，中间结果别塞进上下文
date: 2026-12-28 08:00:00 +0800
category: ai
tags:
  - AI 工程图解
---

Anthropic 写：代理若把成百上千个工具定义和中间结果一次性塞进上下文，还没开始干活就挤满了；先按需搜工具、用代码编排调用、再用示例教参数，才能在大工具库里又省上下文又少选错。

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

文章标题是 *Introducing advanced tool use on the Claude Developer Platform*。页面写明作者是 Bin Wu，并列出 Adam Jones、Artur Renault、Henry Tay、Jake Noble、Noah Picard、Sam Jiang 与 Claude Developer Platform 团队等贡献者；还写明这项工作建立在 Chris Gorgolewski、Daniel Jiang、Jeremy Fox、Mike Lambert 等先前研究之上。发布日期是 2025 年 11 月 24 日。官方页是 <https://www.anthropic.com/engineering/advanced-tool-use>。本篇不转载页内完整代码样例与演示视频。

全文要解决的问题是：代理要对接成百上千个工具时，若把全部工具定义和中间结果都提前塞进上下文窗口（context window，一次推理能用的最大 token 预算），会占满预算、拖慢推理、也更容易选错工具或填错参数。作者要说明三套能力怎样合在一起用：Tool Search Tool（工具搜索工具）按需发现工具；Programmatic Tool Calling（程序化工具调用）用代码编排多次调用，并把中间结果留在执行环境里；Tool Use Examples（工具使用示例）用样例补上 JSON Schema 说不清的用法约定。

这篇值得读，是因为它没有停在「我们发布了新功能」。它按顺序写清：五台 MCP（Model Context Protocol，模型上下文协议）服务器怎样把约 55K token 的定义顶进窗口；`defer_loading: true` 怎样让定义先不进上下文；程序化调用怎样把「两千多条费用明细」压成「超预算的两三个人」；示例怎样把准确率从约 72% 提到约 90%。页上的百分比与基准数字是作者给出的内部或评测观察，本篇只转述，不复测。

用户没有提供全文。下面按我打开的这一页，依原文顺序做详细转述。短句里的专名保留原文写法。不是逐段完整翻译。

我把这篇和本栏已读几篇放在一起时的读法，先标在这里：2026 年 11 月 23 日写过上下文预算；12 月 24 日写过用代码执行处理 MCP 结果；12 月 25 日写过技能文件夹；12 月 27 日写过沙箱边界。这一页谈的是：工具定义与中间结果怎样从「默认全进窗口」改成「先搜、再在代码里编排、用示例教用法」。这是我的对照，不是他们这篇的主张。不要把 12 月 24 日那篇「MCP 上跑代码」整页补进本篇，除非本页自己写到。

## 按原文顺序拆解
{: #reading}

### 为什么常规工具调用不够

作者开篇写：未来的代理会同时跨几百、上千个工具工作。IDE 助手要管 git、文件、包管理、测试与部署；运维协调者要连 Slack、GitHub、Drive、Jira、公司库和许多 MCP 服务器。若把每个定义都提前塞进上下文，代理还没读请求就可能已经烧掉 50,000+ token。代理应当按需发现并装载相关工具。

作者又写：自然语言式的一次一调，每调一次都要完整推理一遍，中间结果不管有没有用都会堆进上下文。循环、条件、变换更适合用代码写清楚。JSON Schema 只能约束结构合法，说不清可选参数何时该填、哪些组合合理、API 约定是什么。

于是他们发布三件事：Tool Search Tool；Programmatic Tool Calling；Tool Use Examples。内部使用里，例如 Claude for Excel 用程序化调用读写有数千行的表格，而不把整表塞进模型上下文。

### Tool Search Tool：先搜，再展开定义

作者用五台服务器举例：GitHub 约 35 个工具约 26K token；Slack 约 11 个约 21K；再加 Sentry、Grafana、Splunk，合计约 58 个工具、约 55K token，会话还没开始。Jira 单独又可再占约 17K。Anthropic 内部见过优化前工具定义吃掉 134K token。失败也常见：名字相近的工具容易选错，参数也容易填错。

做法是：你仍把全部工具定义交给 API，但对多数工具标 `defer_loading: true`。一开始进 Claude 上下文的，主要是 Tool Search Tool 本身（页上约写 500 token），以及你标成不延迟的少数关键工具。Claude 需要某类能力时再搜；搜索返回引用，再把匹配到的完整定义展开进上下文。例如搜「github」后，只装 `github.createPullRequest` 与 `github.listIssues`，不必把 Slack、Jira、Drive 的五十多个定义一起装上。

作者给出的对照：传统做法把约 72K token 的 50+ MCP 工具定义提前装上，加上对话与系统提示，开工前大约已用约 77K；用搜索工具后，总消耗约 8.7K，并写明可保留约 95% 的上下文窗口，token 用量约减 85%。内部 MCP 评测：Opus 4 从 49% 到 74%；Opus 4.5 从 79.5% 到 88.1%。页上还写：延迟装载的工具一开始不进提示，因此不打断对系统提示与核心工具定义的 prompt caching（提示缓存）。平台提供正则与 BM25 搜索，也可自建嵌入式或其他搜索。

适用条件：工具定义超过约 10K token、选错工具、多服务器 MCP、或可用工具在 10 个以上时更值。工具很少、每个会话几乎全用、或定义本身很短时，收益较小；因为多了一步搜索，要权衡延迟。

### Programmatic Tool Calling：中间结果留在代码环境

作者写传统调用的两个问题。一是中间结果污染上下文：分析 10MB 日志时整文件进窗口；跨表取客户数据时每条记录都堆着。二是推理开销：每调一次工具都要完整推理；五步工作流就是五次推理，再靠自然语言「目测」拼接。

程序化工具调用让 Claude 写代码来编排：在 Code Execution（代码执行）沙箱里跑脚本；脚本需要你的工具时暂停；你经 API 回结果时，结果进脚本环境，不进模型上下文；脚本继续，Claude 只看见最终输出。作者用「谁超出了 Q3 差旅预算」举例：传统做法可能要把二十人的费用明细（两千多行、五十多 KB）全塞进上下文；程序化做法只把超预算的两三个人打印出来，把约 200KB 原始费用压到约 1KB 结果。页上写：复杂研究任务上平均用量从 43,588 降到 27,297 token，约减 37%；少掉多次往返推理；内部知识检索从 25.6% 到 28.5%，GIA 从 46.5% 到 51.2%。

机制上：给工具加 `allowed_callers`，让它们可被代码执行环境调用；Claude 发出带代码的 `server_tool_use`；具体工具请求会带 `caller` 指向那次代码执行；结束后只有 stdout 一类最终结果回给 Claude。适合：大数据只要汇总、三步以上依赖、要先过滤再让模型看、中间数据不该影响推理、或要对许多项并行检查。单次简单查询、或模型必须看见每一步中间结果时，不必硬上。

### Tool Use Examples 与组合用法

作者写：Schema 管得了类型与必填，管不了日期格式、ID 习惯、嵌套何时填、优先级与升级字段怎样配套。`input_examples` 直接在工具定义里给样例调用。内部测试写：复杂参数处理准确率从 72% 提到 90%。适合复杂嵌套、大量可选参数、领域约定、或名字相近的工具；简单工具或 Schema 已能约束清楚时，不必硬加，因为示例本身也占 token。

最佳实践一节收束：先对准最大瓶颈再叠功能——定义膨胀用搜索；中间结果膨胀用程序化调用；参数错误用示例。三者互补：先找对工具，再高效执行，再正确调用。搜索依赖清晰的名字与描述；程序化调用依赖把返回格式写清楚；示例要用真实感数据，并覆盖最小、部分、完整几种模式。页上写这些能力以 beta 提供，需加对应 beta 头；详细接口指向文档与 cookbook。限制也写在适用条件里：不是每个代理每次都要三套全开；数字是作者页上的观察与评测，不是你仓库的保证。

## 图解
{: #figure}

<figure class="diagram">
  <svg viewBox="0 0 720 440" width="100%" height="auto" role="img" aria-label="三层工具用法：先搜定义，代码编排，示例教参数">
    <rect x="40" y="24" width="640" height="72" rx="8" fill="none" stroke="currentColor"/>
    <text x="56" y="54" font-size="15" font-family="sans-serif">旧做法：全部工具定义 + 每次中间结果 → 一起进上下文</text>
    <text x="56" y="78" font-size="13" font-family="sans-serif">还没干活就可能占掉数万 token，也更容易选错、填错</text>
    <rect x="40" y="120" width="200" height="140" rx="8" fill="none" stroke="currentColor"/>
    <text x="56" y="152" font-size="15" font-family="sans-serif">1. Tool Search</text>
    <text x="56" y="180" font-size="13" font-family="sans-serif">defer_loading</text>
    <text x="56" y="206" font-size="13" font-family="sans-serif">先只装搜索工具</text>
    <text x="56" y="232" font-size="13" font-family="sans-serif">命中后再展开定义</text>
    <rect x="260" y="120" width="200" height="140" rx="8" fill="none" stroke="currentColor"/>
    <text x="276" y="152" font-size="15" font-family="sans-serif">2. Programmatic</text>
    <text x="276" y="180" font-size="13" font-family="sans-serif">代码里编排多调</text>
    <text x="276" y="206" font-size="13" font-family="sans-serif">中间结果留沙箱</text>
    <text x="276" y="232" font-size="13" font-family="sans-serif">模型只看最终输出</text>
    <rect x="480" y="120" width="200" height="140" rx="8" fill="none" stroke="currentColor"/>
    <text x="496" y="152" font-size="15" font-family="sans-serif">3. Examples</text>
    <text x="496" y="180" font-size="13" font-family="sans-serif">input_examples</text>
    <text x="496" y="206" font-size="13" font-family="sans-serif">补 Schema 说不清</text>
    <text x="496" y="232" font-size="13" font-family="sans-serif">的格式与组合</text>
    <rect x="40" y="290" width="640" height="120" rx="8" fill="none" stroke="currentColor"/>
    <text x="56" y="326" font-size="15" font-family="sans-serif">先对准最大瓶颈，再按需叠层；不必三套每次全开</text>
    <text x="56" y="354" font-size="13" font-family="sans-serif">定义膨胀 → 搜索；中间结果膨胀 → 程序化调用；参数错误 → 示例</text>
    <text x="56" y="382" font-size="13" font-family="sans-serif">页上百分比是作者观察与评测，不是你仓库的保证</text>
  </svg>
  <figcaption>原创示意图。只根据上文「先搜定义、代码编排、示例教参数」来画，不是 Anthropic 原文里的插图。</figcaption>
</figure>

## 对工程实践的意义
{: #practice}

这篇对工程实践的具体意义，在于把「给代理一张无限工具菜单」改成「菜单可以很大，但窗口里一次只放此刻用得上的定义与最终结果」。工具多，不等于定义要全进提示；能在代码里汇总，就不该让模型「目测」两千行明细；Schema 合法，也不等于用法已经被教会。

适合时的 Agent / 设备例子（标明：这是我的类比，不是原文案例）。做 ESP32 上的 OCPP 充电桩联调代理时，不必把计费、固件仓库、日志平台、工单、聊天机器人的全部 MCP 定义一次塞进会话。更贴近这篇的做法是：默认只留「搜工具」和两三个高频只读查询；桩状态、远端日志、工单创建标 `defer_loading`；要对上百条充电会话算超时率时，用程序化调用在沙箱里聚合，只把超时会话列表回给模型；创建工单的字段用两三条 `input_examples` 写清优先级与标签习惯。写入设备、远端动作或改计费前仍要标停点，例子默认只读或模拟。

保留页上的限制：85%、37%、72%→90% 等是作者给出的观察与评测，不是你仓库的保证；搜索多一步会加延迟；程序化调用要你把返回格式写清楚；示例本身也占 token。本篇不把 beta 头与接口清单整页抄出。
