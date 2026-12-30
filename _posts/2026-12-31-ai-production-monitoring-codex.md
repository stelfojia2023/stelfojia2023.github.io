---
layout: post
title: 告警响了，先让 Codex 把证据拢到一处
date: 2026-12-31 08:00:00 +0800
category: ai
tags:
  - AI 工程图解
---

OpenAI 开发者博客写：半夜告警响时，值班工程师常要在日志、指标与代码之间手工翻找；把 Codex 嵌进现有生产监控，可以在告警当下替人收集证据、对照部署与代码，并提出有边界的修复，但仍要人批准。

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

文章标题是 *Production monitoring with Codex*。作者署名是 Anke Hao、Tony Loehr、Tony Alaniz。页面标注日期是 2026 年 11 月 24 日，栏目是 Codex。官方页是 <https://developers.openai.com/blog/production-monitoring-with-codex>。本篇不转载页内完整演示截图与专有接入细节。

全文要解决的问题是：告警一响，值班工程师往往要在日志、指标、追踪、部署史与代码之间手工对照多种假说——是不是刚发的版本、流量尖峰，还是依赖挂了——根因常要穷尽搜索才清楚。作者作为 Codex 部署工程师，看到许多团队因监控手工、零散而调查慢或告警滞后。他们要说明：怎样把 Codex 嵌进已有生产监控，在告警当下帮人分拣证据、形成有引用的假说、提出有边界的动作，并留下人批准与复盘这一环。

这篇值得读，是因为它没有停在「再开一个聊天窗口问为什么挂了」。它按顺序写清：值班调查卡在哪里；可以把给新 SRE 的信息，拆成触发、收集证据、关联上下文、形成假说、提出有界动作、人批准、核对恢复、记录结果这几步；访问权限怎样从只读、小范围开始；怎样要求每条判断带证据与引用；怎样用复盘把流程收成可复用的 skill；以及演示里用到 Grafana、Kubernetes 与 Codex Security。页上的「Codex 可以第一个醒」是作者对工作流的主张，本篇只转述，不复测。

用户没有提供全文。下面按我打开的这一页，依原文顺序做详细转述。短句里的专名保留原文写法。不是逐段完整翻译。

我把这篇和本栏已读几篇放在一起时的读法，先标在这里：2026 年 12 月 22 日写过解锁 Codex harness；12 月 25 日写过 Agent Skills；12 月 30 日写过 Codex 应用指挥台与自动化审阅队列。这一页谈的是：告警进监控系统之后，代理怎样按「证据 → 假说 → 有界动作 → 人批 → 核对」跑，并把跑通的流程收进 skill。这是我的对照，不是他们这篇的主张。不要把 12 月 30 日那篇「指挥台」整页补进本篇，除非本页自己写到。

## 按原文顺序拆解
{: #reading}

### 半夜告警：手工翻找太慢

作者开篇写：告警在半夜响起时，值班工程师通常冲到电脑前，开始手工搜各种来源，想弄清出了什么事。他们会翻日志、指标与代码，对照多种假说：是不是最近的部署导致的？流量尖峰？依赖失败？

作者接着写：作为 Codex 部署工程师，他们常看到工程团队因监控系统手工或零散，而调查缓慢或告警滞后。根因往往在穷尽搜索之前都不清楚——值班必须手工对比多个平台上的现象，才能确认或排除一大批假说。

Codex 可以在告警发生时就帮上忙：替人分拣不同信息源。一旦它嵌进现有生产监控系统，就能用团队已经在用的工具来分诊，并识别根因。页上写，演示会走查用 Grafana、Kubernetes 与 Codex Security 的调查。

### 把给新 SRE 的信息，拆成可执行步骤

作者写：回到那条告警，想想怎样把 Codex 接进流程。高层次上，不妨问：你会给一个刚上手生产监控的 SRE 哪些信息？

页上按顺序列了八步，并标成证据、推理、动作与批准、核对与学习几组：

1. 触发：告警、事故或操作员请求。
2. 收集证据：日志、追踪、指标与运行时状态。
3. 关联上下文：代码、部署、配置与事故史。
4. 形成假说：有证据支撑的原因，以及能区分假说的检验。
5. 提出有界动作：具体、可回退，并链回证据。
6. 人批准：具名批准者授权；批准后才应用改动。
7. 核对恢复：检查事先约定、可信的恢复信号；若已恢复，记录结果。
8. 记录结果：发现、决定、结果与后续。若被拒，修订提案；若未恢复，继续调查。

这些是作者给出的工作流骨架，不是对本站仓库的保证。

### 先给对的访问，而且默认只读

作者写：第一步是确保 Codex 能拿到判断所需的上下文，包括追踪、运行时状态或部署史，并且给代理的说明要写清那些来源是什么、在哪里。要记住渐进披露（progressive disclosure，先给必要的，需要时再扩大）：对这些来源的访问通常应是只读；最好从小范围开始，真有需要再拓宽。为此可以在那些系统里建服务账号，细粒度控制 Codex 能碰哪些资源。

页上还画了三层：可观测平台负责侦测告警并存证据；Codex 执行环境负责把证据、代码与工具接上；模型推理层提供 OpenAI 模型。

### 提出修复：要引用，要有界，最好带回滚

作者写：有了这些上下文，Codex 可以跨来源汇总信息，形成关于根因的假说。这里的说明应要求它做的每条判断都带证据与引用，好让审阅者能看懂理由。也可以试多代理：例如一个执行代理做根因分析（RCA），一个审阅代理挑战执行方的假说。页上注：若要了解单代理与多代理，可看 Codex subagents 指南。

下一步是让 Codex 提出有界方案。为保证它基于证据，方案应回扣 RCA 与引用；最好还附带回滚计划。提案可以是报告，也可以是拉取请求。

### 人批准、核对恢复，再复盘

作者写：在人在回路（human-in-the-loop）工作流里，人批准者应是守门员，授权方案。改动应用后，Codex 可与人一起，在它一开始被授权访问的同一批来源上核对恢复信号。事故解决后，Codex 也可协助事后复盘与结果记录。

### 把跑通的流程收成可复用 skill

作者写：要用代表性场景——例如过去的事故——把这套流程走几遍。每一次都像彩排：找出摩擦点，把教训回灌进下一步说明。

流程经几轮实战后，再看怎样做成可重复工作流。作者推荐的做法，是把 runbook 收成 skills，把否则只存在于人口口相传的知识固化下来。彩排里学到的，用来 refining：

1. 认出 Codex 需要的上下文：列出它调查时用过的连接器；用更少来源重跑同一事故，记下它还缺哪类证据才能下结论。
2. 改说明：找到有人不得不纠正 Codex 的那一步；更新该步，指向正确来源或补上缺失上下文，再彩排。
3. 比较代理布置：同一事故先单代理，再加审阅者；比较多久找到根因与缓解、以及人多久要纠正一次。

流程大体标准化后，把它收进 Codex skill 或插件，让不同成员都能复用。页上结尾写：下次凌晨三点告警响，Codex 可以是第一个醒的。这些是作者的产品叙事，不是对任意仓库的保证。

## 图解
{: #figure}

<figure class="diagram">
  <svg viewBox="0 0 720 480" width="100%" height="auto" role="img" aria-label="告警进 Codex：证据、假说、有界动作与人批">
    <rect x="40" y="24" width="640" height="72" rx="8" fill="none" stroke="currentColor"/>
    <text x="56" y="54" font-size="15" font-family="sans-serif">告警 / 事故 / 操作员请求触发</text>
    <text x="56" y="78" font-size="13" font-family="sans-serif">目标不是另开聊天窗，而是嵌进已有监控与工具</text>
    <rect x="40" y="116" width="200" height="140" rx="8" fill="none" stroke="currentColor"/>
    <text x="56" y="148" font-size="15" font-family="sans-serif">1. 证据</text>
    <text x="56" y="176" font-size="13" font-family="sans-serif">日志 / 追踪 / 指标</text>
    <text x="56" y="202" font-size="13" font-family="sans-serif">运行时状态</text>
    <text x="56" y="228" font-size="13" font-family="sans-serif">访问默认只读、小范围</text>
    <rect x="260" y="116" width="200" height="140" rx="8" fill="none" stroke="currentColor"/>
    <text x="276" y="148" font-size="15" font-family="sans-serif">2. 推理</text>
    <text x="276" y="176" font-size="13" font-family="sans-serif">对照代码与部署史</text>
    <text x="276" y="202" font-size="13" font-family="sans-serif">假说必须带引用</text>
    <text x="276" y="228" font-size="13" font-family="sans-serif">可加审阅代理挑战</text>
    <rect x="480" y="116" width="200" height="140" rx="8" fill="none" stroke="currentColor"/>
    <text x="496" y="148" font-size="15" font-family="sans-serif">3. 动作</text>
    <text x="496" y="176" font-size="13" font-family="sans-serif">有界、可回退提案</text>
    <text x="496" y="202" font-size="13" font-family="sans-serif">报告或拉取请求</text>
    <text x="496" y="228" font-size="13" font-family="sans-serif">具名批准后才改</text>
    <rect x="40" y="280" width="640" height="72" rx="8" fill="none" stroke="currentColor"/>
    <text x="56" y="310" font-size="15" font-family="sans-serif">4. 核对与学习：用同一批可信信号看是否恢复，再记结果与后续</text>
    <text x="56" y="334" font-size="13" font-family="sans-serif">未恢复则继续查；被拒则改提案。彩排几次后，把 runbook 收成 skill</text>
    <rect x="40" y="372" width="640" height="84" rx="8" fill="none" stroke="currentColor"/>
    <text x="56" y="404" font-size="15" font-family="sans-serif">限制：代理替人分拣证据，不代替人批准写入或远端变更</text>
    <text x="56" y="430" font-size="13" font-family="sans-serif">页上的 Grafana / Kubernetes 演示是作者场景；接入范围与权限要你自己配</text>
  </svg>
  <figcaption>原创示意图。只根据上文「触发—证据—假说—有界动作—人批—核对—收成 skill」来画，不是 OpenAI 原文里的插图。</figcaption>
</figure>

## 对工程实践的意义
{: #practice}

这篇对工程实践的具体意义，在于把「问模型为什么挂了」改成「先给只读证据通道与明确说明，再要求带引用的假说与有界提案，最后由人批准并核对恢复」。监控接入不是把密钥整库交给代理；作者反复写的是渐进披露、服务账号与默读。多代理也不是默认更强；它被放在「执行做 RCA、审阅挑战假说」这一可比较的布置里。skill 也不是事后贴的标签；它是彩排里改过说明、比过布置之后，把 runbook 固化下来的结果。

适合时的 Agent / 设备例子（标明：这是我的类比，不是原文案例）。做 ESP32 上的 OCPP 充电桩场站监控时，告警可以是「某桩会话异常中断率升高」。更贴近这篇的做法是：先给 Codex 只读权限看桩侧日志、场站指标与最近固件/配置发布记录；说明里要求每条假说引用具体日志行或发布单；提案只允许「回滚到上一已知良好配置」这类有界、可回退动作；写入场站或推固件前必须具名批准。写入远端设备、改计费或推正式分支前仍要标停点，例子默认只读或模拟。

保留页上的限制：演示栈是 Grafana、Kubernetes 与 Codex Security，不是你场站的保证；访问要从只读小范围扩；「第一个醒」仍取决于你是否真把触发、证据源与批准门接上。本篇不把页内私有界面与完整连接器清单整页抄出。
