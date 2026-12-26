---
layout: post
title: 沙箱先画边界，再少点同意
date: 2026-12-27 08:00:00 +0800
category: ai
tags:
  - AI 工程图解
---

Anthropic 写：Claude Code 若每一步都要人点同意，既慢又会养成「点过就算」；先用操作系统级沙箱画好文件与网络边界，代理才能在圈内更自主，圈外仍立刻拦住。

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

文章标题是 *Beyond permission prompts: making Claude Code more secure and autonomous*。作者署名为 David Dworken 与 Oliver Weller-Davies；页上还列出 Meaghan Choi、Catherine Wu、Molly Vorwerck、Alex Isken、Kier Bradwell、Kevin Garcia 等贡献者。发布日期是 2025 年 10 月 20 日。官方页是 <https://www.anthropic.com/engineering/claude-code-sandboxing>。本篇不转载页内完整配置脚本与演示截图。

全文要解决的问题是：Claude Code 要读写代码、改多文件、跑命令来验证；权限开大了会抬高提示注入（prompt injection）的风险，权限开小了又要人不断点「同意」。作者要说明：用沙箱（sandboxing）预先划定文件系统与网络边界，怎样在少打断的同时把越界动作拦住；并介绍沙箱化的 bash 工具，以及在网页端隔离云会话的做法。

这篇值得读，是因为它没有停在「我们更安全了」的宣布。它按顺序写清：默认可读、改写要批的旧模型怎样导致同意疲劳；文件系统隔离与网络隔离为什么必须同时有；沙箱内怎样少问、越界怎样立刻提示；网页端又怎样把 git 凭据留在沙箱外、经代理校验后再推。页上的「内部使用可减少约 84% 权限提示」是作者给出的内部观察，本篇只转述，不复测。

用户没有提供全文。下面按我打开的这一页，依原文顺序做详细转述。短句里的专名保留原文写法。不是逐段完整翻译。

我把这篇和本栏已读几篇放在一起时的读法，先标在这里：2026 年 11 月 23 日写过上下文预算；12 月 6 日写过 Codex 沙箱内部；12 月 13 日写过怎样约束 Claude；12 月 26 日写过多代理并行与任务锁。这一页谈的是本地代理循环里，操作系统边界怎样替代「每一步人工点同意」。这是我的对照，不是他们这篇的主张。

## 按原文顺序拆解
{: #reading}

### 权限模型与同意疲劳

作者开篇写：在 Claude Code 里，Claude 会与你一起写、测、调试代码，浏览仓库、改多个文件、跑命令核对结果。把这么大的代码与文件访问权交给它，会带来风险，尤其是提示注入。

为应对这一点，他们在沙箱之上加了两项能力：给开发者更安全的工作区，同时让 Claude 少要权限提示、更能自主跑。作者写：在内部使用里，沙箱可把权限提示安全地减少约 84%。先定边界，再在边界内放开，安全和能动性一起提高。

旧模型是基于权限的：默认只读；要改文件或跑命令，多半要明确批准。也有例外：像 `echo`、`cat` 这类较安全的命令会自动放行，但多数操作仍要人点。作者写：不停点「批准」会拖慢开发，也会造成「同意疲劳」——人不再细看自己在批什么，反而更不安全。

### 沙箱：文件系统与网络两道边界

作者写：沙箱预先划好 Claude 可自由活动的范围，而不是每一步都问。启用后，权限提示大幅减少，同时安全性提高。

做法建立在操作系统级能力上，形成两道边界：

1. **文件系统隔离**：Claude 只能访问或修改指定目录。这有助于防止被提示注入的 Claude 去改敏感系统文件。
2. **网络隔离**：Claude 只能连到已批准的服务器。这有助于防止被注入的 Claude 外泄敏感信息，或下载恶意软件。

作者强调：有效沙箱必须两道都有。没有网络隔离，被攻破的代理仍可能把 SSH 密钥等文件送出去；没有文件系统隔离，被攻破的代理更容易逃出沙箱再拿网络。两道一起用，才能给 Claude Code 用户更安全、也更快的代理体验。

### 沙箱化的 bash；网页端云沙箱

**沙箱化 bash 工具。** 作者写：他们引入一套沙箱运行时（页上写作 beta / research preview），可规定代理能碰哪些目录、哪些网络主机，而不必每次起一整套容器来管。它也能用来沙箱任意进程、代理和 MCP 服务器，并以开源 research preview 发布。

在 Claude Code 里，这套运行时用来沙箱 bash 工具：在你定的限度内，Claude 可更自主地跑命令，少弹权限提示。一旦它要碰沙箱外的东西，你会立刻收到通知，再决定放不放。

底层用的是 Linux bubblewrap、macOS seatbelt 这类操作系统原语，限制不仅罩住 Claude Code 自己，也罩住命令再拉起的脚本、程序与子进程。文件系统一侧：默认可读写当前工作目录，阻止改目录外的文件。网络一侧：只允许经 Unix 域套接字连到沙箱外的代理服务器；该代理再按域名限制与用户确认来放行新请求；也可定制代理，给外发流量加任意规则。路径与域名都可配置。

作者收束：即便提示注入成功，也仍被隔离，不能轻易偷 SSH 密钥，或回连攻击者服务器。起步方式是在 Claude Code 里跑 `/sandbox`，并查看安全模型文档；他们也开源了这套能力，希望别的团队用来加固自己的代理。

**Claude Code on the web。** 作者写：同一天还发布网页版 Claude Code，在云端隔离沙箱里跑每一次会话；会话对那台服务器有充分访问，但敏感凭据（如 git 凭据、签名密钥）不进沙箱。即便沙箱内代码被攻破，用户仍被保护，免受进一步伤害。

网页端用自定义代理服务透明处理 git：沙箱内的 git 客户端用作用域受限的凭据连到该服务；代理核验凭据与交互内容（例如只推到已配置分支），再附上正确认证令牌后发往 GitHub。

### 怎样开始；限制写在哪里

作者写：沙箱化 bash 与网页端 Claude Code，在安全与生产力两边都有实质改进。起步三步：在 Claude 里跑 `/sandbox` 并看配置文档；到 claude.com/code 试用网页端；若自建代理，可看开源沙箱代码并考虑接入。

页上没有把「少 84% 提示」写成所有仓库、所有工作流的保证；它标明是内部使用中的观察。沙箱仍依赖你怎样配置允许的路径与域名；越界时仍要人判断放不放。本篇不把开源 runtime 的接口清单整页抄出。

## 图解
{: #figure}

<figure class="diagram">
  <svg viewBox="0 0 720 420" width="100%" height="auto" role="img" aria-label="沙箱：文件系统与网络边界，圈内少问、圈外拦住">
    <rect x="40" y="24" width="640" height="80" rx="8" fill="none" stroke="currentColor"/>
    <text x="56" y="56" font-size="15" font-family="sans-serif">旧模型：默认可读，改写与多数命令要人点同意</text>
    <text x="56" y="82" font-size="13" font-family="sans-serif">不停批准 → 慢，也容易「点过就算」</text>
    <rect x="40" y="130" width="300" height="120" rx="8" fill="none" stroke="currentColor"/>
    <text x="56" y="162" font-size="15" font-family="sans-serif">文件系统隔离</text>
    <text x="56" y="190" font-size="13" font-family="sans-serif">可读写指定目录</text>
    <text x="56" y="216" font-size="13" font-family="sans-serif">拦目录外改写</text>
    <rect x="380" y="130" width="300" height="120" rx="8" fill="none" stroke="currentColor"/>
    <text x="396" y="162" font-size="15" font-family="sans-serif">网络隔离</text>
    <text x="396" y="190" font-size="13" font-family="sans-serif">只经域外代理出网</text>
    <text x="396" y="216" font-size="13" font-family="sans-serif">域名要批准 / 可定制规则</text>
    <rect x="40" y="278" width="640" height="110" rx="8" fill="none" stroke="currentColor"/>
    <text x="56" y="314" font-size="15" font-family="sans-serif">圈内：bash 可更自主，少弹权限提示</text>
    <text x="56" y="342" font-size="13" font-family="sans-serif">越界：立刻通知，由人决定放行与否</text>
    <text x="56" y="368" font-size="13" font-family="sans-serif">网页端另把 git 凭据留在沙箱外，经代理校验后再推</text>
  </svg>
  <figcaption>原创示意图。只根据上文「两道隔离、圈内少问、越界通知、网页端凭据外置」来画，不是 Anthropic 原文里的插图。</figcaption>
</figure>

## 对工程实践的意义
{: #practice}

这篇对工程实践的具体意义，在于把「代理要不要 root」改成「先写清它能碰的目录与主机，再在圈内少打断」。没有文件系统边界，提示注入一旦得手就能改敏感文件；没有网络边界，敏感文件仍可能被送走。少问不等于不问：越界仍要人看一眼。

适合时的 Agent / 设备例子（标明：这是我的类比，不是原文案例）。做 ESP32 上的 OCPP 充电桩固件调试时，不必让代理对整台开发机任意写盘、任意出网。更贴近这篇的做法是：沙箱只放开当前固件仓库与指定的包镜像域名；烧录器、量产密钥目录与生产 OCPP 后端主机默认在圈外；代理若要碰圈外路径或新域名，停下来由人决定。写入设备、远端动作前仍要标停点，例子默认只读或模拟。

保留页上的限制：84% 是内部观察，不是你仓库的保证；沙箱配置错了，边界就错了；网页端把凭据留在外，本地 `/sandbox` 仍要你自己把允许列表写对。
