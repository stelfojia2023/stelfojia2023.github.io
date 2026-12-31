---
layout: post
title: 安全审查要先进仓库，再跟进流水线
date: 2027-01-01 08:00:00 +0800
category: ai
tags:
  - AI 工程图解
---

OpenAI 开发者博客写：代理写码加快后，人工安全审查跟不上；要把威胁模型、安全策略与可检查的发现写进仓库，再把 Codex Security 接到本地、拉取请求与 CI，而不是另开一个事后聊天窗。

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

文章标题是 *Building security review into your SDLC with Codex Security*。作者署名是 Vanessa Sauter，职位写 Cyber Deployment Engineer at OpenAI。页面标注日期是 2026 年 11 月 23 日，栏目是 Codex。官方页是 <https://developers.openai.com/blog/building-security-review-into-your-sdlc-with-codex-security>。本篇不转载页内完整命令演示与专有配置截图。

全文要解决的问题是：AI 加速软件开发生命周期（SDLC，Software Development Life Cycle，从需求到上线的一整套开发流程）之后，安全团队仍要拦住不安全代码进库，但人工对拉取请求（PR）的安全审查跟不上代理生产与改代码的速度。应用安全项目过去按人的节奏走：实现前设计评审、对最危险的 PR 手工过一遍、再定期消化漏洞积压。作者主张：现在要部署与「代理化 SDLC」同速的代理化安全工作流。

这篇值得读，是因为它没有停在「再多开几个安全聊天窗口」。它按顺序写清：四条原则（系统上下文、嵌进开发、故意设范围与阈值、发现可检查）；`AGENTS.md`、`SECURITY.md`、威胁模型与知识库怎样分工；怎样用 Codex Security 接 GitHub Cloud、桌面与 CLI；diff 扫描、路径扫描与依赖扫描各自干什么；以及「先几个关键仓库试准，再扩」。页上的产品名与默认阈值是作者给出的产品叙事，本篇只转述，不复测。

用户没有提供全文。下面按我打开的这一页，依原文顺序做详细转述。短句里的专名保留原文写法。不是逐段完整翻译。

我把这篇和本栏已读几篇放在一起时的读法，先标在这里：2026 年 12 月 25 日写过 Agent Skills；12 月 30 日写过 Codex 应用指挥台；12 月 31 日写过生产监控里用 Codex 拢证据。这一页谈的是：安全审查怎样先种进仓库上下文，再嵌进本地与 PR，并把发现写成可检查报告。这是我的对照，不是他们这篇的主张。不要把 12 月 31 日那篇「告警—证据—人批」整页补进本篇，除非本页自己写到。

## 按原文顺序拆解
{: #reading}

### 代理写得快，安全审查不能还按人的节奏

作者开篇写：AI 加速 SDLC，给安全工作流加压。安全团队需要在不安全代码被提交之前拦住它；但人工对 PR 的安全审查，跟不上代理生产与修改代码的速度。

作者接着写：应用安全项目过去跟着人的开发节奏：实现前设计评审、对最危险的 PR 手工过一遍、再定期消化漏洞积压。要跟上，就必须部署与代理化 SDLC 同速的代理化安全工作流。

这篇先给四条原则，再讲怎样用 Codex Security 与 CLI 建这些工作流。

### 四条原则：上下文、嵌入、范围、可检查

作者写，扩大安全审查能力，需要清楚的评价依据，也需要团队能评估结果的方式。四条原则是：

1. 给代理系统专属上下文。代理要懂资产、信任边界与安全要求，才能评价一次改动。威胁模型、仓库安全策略与架构文档把这些知识放进可取处。定期审这些材料并保持更新，代理的调查才有可靠地基。
2. 把审查嵌进开发。安全反馈应在改动仍在进行时到开发者手里。接到本地工作、拉取请求与 CI，并写清何时触发。这样安全审查才是开发过程的固定一环。
3. 故意设定审查范围与报告阈值。范围应对准这次改动及其可能牵动的组件。diff 扫描、组件评估与全仓扫描用途不同。报告阈值也应对准风险，给认证、计费等敏感区域更多注意力。
4. 让发现可检查。审阅者要有足够信息判断发现、决定下一步。报告应写清相关代码位置、推理、严重度、置信度与修复指引；也应标明审了什么、排除了什么、推迟了什么，好让人看清调查边界。

这些是作者给出的原则，不是对本站仓库的保证。

### 先种上下文：威胁模型、`SECURITY.md`、知识库

作者写：`AGENTS.md` 放共享工程说明，统一期望；`SECURITY.md` 告诉 Codex 组织希望怎样评价与报告；威胁模型描述系统的安全现实。三者有重叠，但威胁模型通常是更广策略的一部分。

页上举例：威胁模型应写资产、入口、攻击者可控输入、信任边界、认证假设、特权操作与高风险组件。单独提交为 `docs/security/threat-model.md`，好让 Codex Security 在 PR 审查与安全扫描时引用。

`SECURITY.md` 则写安全不变量、哪些发现该报、严重度怎样对照、以及范围外项。知识库再给某次扫描补充架构、策略或运行上下文；可用 `--knowledge-base` 传给 CLI。

作者强调：没有指定威胁模型时，Codex 会为每次安全审查重新生成威胁模型。生成时要特别注意代码 alone 建不起来的假设，例如补偿控制与跨服务责任。页上用 Backstage 开源门户说明：若把认证与目录插件当成隔离，可能错；威胁模型若写清「分离主机不等于安全边界」，审查才能去查部署配置与访问授权。入口、信任边界或特权操作一变，就应回头改威胁模型。

### Codex Security：本地、PR、CLI 与阈值

作者写：上下文就绪后，选与现有开发过程合拍的审查工作流。本地审查在开 PR 前给反馈；自动 PR 审查给团队固定检查点；CLI 支持明确目标、保存产物或自定义 CI。也可以并用多种；但应先从一个工作流开始，在团队熟悉的改动上看结果，再扩大。

GitHub Cloud 上，最快的自动安全审查入口是 ChatGPT 里的 Security Review（与 Codex Code Reviews 同一产品面）。作者区分：Code Review 偏工程问题（会不会弄坏产品、数据损坏、兼容性）；Security Review 偏安全风险（认证授权绕过、跨租户、注入与不安全解析、敏感数据暴露）。

自动报告默认 High（只贴 High 与 Critical）；手动请求默认 Medium。可按路径覆盖阈值：认证、支付、密码学、CI、基础设施可降阈值；噪声大或低风险区域可保持更高阈值。作者用 Apache Superset 举例：全仓保持 High，但对 `superset/security/` 等路径降到 Low 或 Medium。

桌面端可在安全页对 PR 或未提交改动做交互式审查；也可在仓库项目里调用技能，例如对当前分支做 Security Diff Scan。CLI 则可对工作树、`--diff`、`--path` 做扫描；产物包括 `report.md`、`scan-manifest.json`、`findings.json`、`coverage.json`。作者写：`--diff` 与 `--path` 是不同模式，不能合并成一次扫描。

### 供应链与收束

作者后半写：CLI 也可评估依赖变更与 Dependabot 告警；可用技能做可达性与可利用性分拣；也可在 CI 里对 `package.json` 变更跑扫描。收束句写：代理写得越多，安全团队越要为代理化系统搭脚手架，让它们能跨代码库做应用安全推理，并在可能提交不安全代码时设门。先从几个关键仓库开始，提交威胁模型与安全策略，再看代理对照企业上下文与代码的推理准不准；有信心后再扩仓库与流水线。

页上还链到安全用例文档与 Daybreak Defense Factory；本篇不展开那些外链产品页。

## 图解
{: #figure}

<figure class="diagram">
  <svg viewBox="0 0 720 500" width="100%" height="auto" role="img" aria-label="安全审查：先种上下文，再嵌进本地、PR 与 CI">
    <rect x="40" y="24" width="640" height="88" rx="8" fill="none" stroke="currentColor"/>
    <text x="56" y="54" font-size="15" font-family="sans-serif">仓库上下文（先种，再审）</text>
    <text x="56" y="78" font-size="13" font-family="sans-serif">AGENTS.md 管工程期望 · SECURITY.md 管怎样评与报</text>
    <text x="56" y="100" font-size="13" font-family="sans-serif">threat-model.md + docs/security 知识库</text>
    <rect x="40" y="132" width="200" height="150" rx="8" fill="none" stroke="currentColor"/>
    <text x="56" y="164" font-size="15" font-family="sans-serif">1. 本地</text>
    <text x="56" y="192" font-size="13" font-family="sans-serif">未提交改动 / 工作树</text>
    <text x="56" y="218" font-size="13" font-family="sans-serif">改动还热时就能查</text>
    <text x="56" y="244" font-size="13" font-family="sans-serif">先从一个工作流试</text>
    <rect x="260" y="132" width="200" height="150" rx="8" fill="none" stroke="currentColor"/>
    <text x="276" y="164" font-size="15" font-family="sans-serif">2. PR</text>
    <text x="276" y="192" font-size="13" font-family="sans-serif">自动或手动 Security Review</text>
    <text x="276" y="218" font-size="13" font-family="sans-serif">阈值按全仓与路径设</text>
    <text x="276" y="244" font-size="13" font-family="sans-serif">发现贴回 PR 可检查</text>
    <rect x="480" y="132" width="200" height="150" rx="8" fill="none" stroke="currentColor"/>
    <text x="496" y="164" font-size="15" font-family="sans-serif">3. CI / CLI</text>
    <text x="496" y="192" font-size="13" font-family="sans-serif">diff / path / 依赖扫描</text>
    <text x="496" y="218" font-size="13" font-family="sans-serif">产物：报告与覆盖说明</text>
    <text x="496" y="244" font-size="13" font-family="sans-serif">模式不要硬拼成一次</text>
    <rect x="40" y="304" width="640" height="72" rx="8" fill="none" stroke="currentColor"/>
    <text x="56" y="334" font-size="15" font-family="sans-serif">四条原则：系统上下文 · 嵌进开发 · 故意设范围与阈值 · 发现可检查</text>
    <text x="56" y="358" font-size="13" font-family="sans-serif">Code Review 问会不会弄坏产品；Security Review 问会不会留下安全漏洞</text>
    <rect x="40" y="396" width="640" height="80" rx="8" fill="none" stroke="currentColor"/>
    <text x="56" y="428" font-size="15" font-family="sans-serif">限制：没有威胁模型与策略，代理只能猜；先几个关键仓试准再扩</text>
    <text x="56" y="454" font-size="13" font-family="sans-serif">页上的默认阈值与示例路径是作者场景；接入范围与密钥要你自己配</text>
  </svg>
  <figcaption>原创示意图。只根据上文「先种上下文 → 本地 / PR / CI → 可检查发现」来画，不是 OpenAI 原文里的插图。</figcaption>
</figure>

## 对工程实践的意义
{: #practice}

这篇对工程实践的具体意义，在于把「事后问模型这段代码安不安全」改成「先把威胁模型与安全策略写进仓库，再把审查接到改动还热的地方，并要求发现带位置、推理与覆盖边界」。安全接入不是把整仓密钥交给代理；作者反复写的是知识库、路径阈值与可检查报告。Code Review 与 Security Review 也不是同义词；一个问工程损坏，一个问安全漏洞。CLI 的 diff 与 path 也不能混成一次扫描，免得覆盖边界说不清。

适合时的 Agent / 设备例子（标明：这是我的类比，不是原文案例）。做 ESP32 上的 OCPP 充电桩固件仓时，更贴近这篇的做法是：先提交 `docs/security/threat-model.md`（桩侧会话令牌、计费变更、远端固件入口）与 `SECURITY.md`（跨桩租户隔离、密钥不得回显）；本地对未提交改动跑 diff 扫描；对 `src/auth/`、`src/billing/` 降报告阈值；写入远端设备或推正式分支前仍要人批。写入远端设备、改计费或推正式分支前仍要标停点，例子默认只读或模拟。

保留页上的限制：演示栈是 Codex Security、GitHub Cloud 与 CLI，不是你场站的保证；没有上下文就谈不上「代理已经懂你的边界」；「先几个关键仓」仍取决于你是否真把威胁模型、阈值与审阅门接上。本篇不把页内私有界面与完整命令清单整页抄出。
