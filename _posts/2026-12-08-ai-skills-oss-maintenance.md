---
layout: post
title: 技能写进仓库，再让 AGENTS.md 强制调用
date: 2026-12-08 08:00:00 +0800
category: ai
tags:
  - AI 工程图解
---

OpenAI 这篇讲他们怎样用仓库内的 skills、`AGENTS.md` 和 GitHub Action，把 Agents SDK 两个公开仓库里的验证、发布、集成测试和 PR 交接，收成可重复的工作流。难处不是再写一份说明书，而是把「什么时候必须跑哪一套」钉进仓库。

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

文章标题是 *Using skills to accelerate OSS maintenance*。页面挂在 OpenAI Developers 博客。我打开的页面没有列出个人作者，结构化信息里把它当作 OpenAI 团队的工程说明。我读的官方页是 <https://developers.openai.com/blog/skills-agents-sdk>。文中的链接与命令留在那一页，本篇不转载截图。

全文要解决的问题是：维护一个活跃的开源 SDK，会反复碰到同一类工程活——改了运行时代码就要跑固定验证栈、准备发布前要看兼容性、示例要能非交互跑完、交接时要有一致的 PR 草稿。这些活如果每次靠人临场想起，就会拖住吞吐。他们用 Codex，在 OpenAI Agents SDK 的 Python 与 TypeScript 两个仓库里，把这类活收成仓库本地的 skills，再用 `AGENTS.md` 写成触发条件，必要时用 Codex GitHub Action 在 CI 里跑同一套。

页面给出的吞吐数字是：2025 年 12 月 1 日到 2026 年 2 月 28 日，两仓合并了 457 个拉取请求；前三个月（2025 年 9 月 1 日到 11 月 30 日）是 316 个（Python：182 → 226；TypeScript：134 → 231）。截至 2026 年 3 月 6 日前后 30 天窗口，Python 包大约 1470 万次 PyPI 下载，TypeScript 包大约 150 万次 npm 下载。这些是他们写下的数字，不是我复测的。

这篇值得读，是因为它不是「我们装了 skills」的发布公告。它按顺序写了：skills 怎样按渐进披露进上下文；哪些触发必须写进 `AGENTS.md`；`description` 怎样当路由契约；确定性的壳命令怎样沉进 `scripts/`；示例与发布检查怎样把模型判断和脚本证据拆开；以及 PR 自动审在哪一类改动上可以扛主审、哪一类仍要人拍板。

用户没有提供全文。下面按我打开的这一页，依原文顺序做详细转述。短句里的专名保留原文写法。不是逐段完整翻译。我没有在这两个 SDK 仓库里跑过他们的 skills，也没有复测那 457 个拉取请求。

我把这篇和上一篇放在一起时的读法，先标在这里：上一篇谈的是活系统换实现时，谁来证明新的还像旧的。这一页谈的是日常维护里，谁来强制「该跑的验证已经跑过」。这是我的对照，不是他们这篇的主张。

## 按原文顺序拆解
{: #reading}

### 先把工作流放进仓库

页面一开头就把设置压成四条：仓库策略在 `AGENTS.md`；仓库本地 skills 在 `.agents/skills/`；skills 里可选的 scripts、references、assets；同一套流程要进 CI 时，用 Codex GitHub Action。他们写：这套设置给 Codex 稳定的仓库上下文，从而提高重复工程活的速度和准确度。

技能（skill）被写成一小包操作知识：一份 `SKILL.md` 清单，外加可选的 `scripts/`、`references/`、`assets/`。Codex 的定制文档被他们引来说明：skills 适合可重复流程，因为能带着更丰富的说明、脚本和参考，却不必一上来塞满代理的上下文。渐进披露（progressive disclosure）在这里写成三步：先看见 `name` 和 `description` 这类元数据；只有选中这个 skill 才加载 `SKILL.md`；需要时再读 references 或跑 scripts。

两个 SDK 仓库都把工作流放在代码旁边。Python 仓作为更简单的基线，列了这些 skill：`code-change-verification`、`docs-sync`、`examples-auto-run`、`final-release-review`、`implementation-strategy`、`openai-knowledge`、`pr-draft-summary`、`test-coverage-improver`。JavaScript 仓沿用同一模式，再加几项针对 npm 单体仓和发布流程的：`changeset-validation`、`integration-tests`、`pnpm-upgrade`。他们强调：比名单本身更要紧的是模式——每个 skill 有窄契约、清楚的触发、具体的输出。

有些最有用的 skill 不是硬门禁。`docs-sync` 和 `test-coverage-improver` 是先报告、再请批准才改的流程。Python 仓里，`docs-sync` 把源码里的 docstring 和注释当作生成参考文档的真源，而不是手改生成结果。JavaScript 仓的 `pnpm-upgrade` 则把本地 pnpm 版本、`packageManager` 和 workflow 钉一起更新，避免大范围搜索替换。

### 用 AGENTS.md 把调用写成强制条件

技能只有在「对的时机必须用」时才更有用。那一层靠 `AGENTS.md`。页面按 AGENTS.md 指南写：这些文件随仓库走，在代理开工前生效，并且建议保持短小。Agents SDK 两仓用这块空间写 Codex 每次都该遵守的规则，并把最高价值的规则放在靠前的位置。

实际写法是短的 if/then。编辑运行时或 API、可能碰到兼容边界之前，先调用 `$implementation-strategy`。改动碰到 SDK 代码、测试、示例或构建行为，调用 `$code-change-verification`。JavaScript 包改动碰到发布元数据，调用 `$changeset-validation`。工作碰到 OpenAI API 或平台集成，调用 `$openai-knowledge`。活做完、要交接时，调用 `$pr-draft-summary`。页面给了一份压缩样例，把项目概览、强制 skill 用法、构建与测试命令、兼容规则放在同一处；真文件再叠上各仓细节。链接指向两仓各自的 `AGENTS.md`，本篇不整份转载。

`AGENTS.md` 也不只写 skill 触发。Python 仓还在这里记下公开 API 的兼容规则：保留已导出构造参数和 dataclass 字段的位置含义；能追加就在末尾加可选参数；不得不重排时加兼容测试。他们把这写成模式：把发布关键的兼容规则，和 skill 触发放在同一处。

`$code-change-verification` 被单独拆开讲。规则不是「永远跑很长的验证栈」，而是「运行时代码、测试、示例或构建/测试行为变了，就要跑；没通过就不能把活标成完成」。条件部分让纯文档改动保持轻；强制部分让 SDK 代码改动走仓库的标准验证。真正的命令序列写在 skill 里：Python 是 `make format`、`make lint`、`make typecheck`、`make tests`；JavaScript 是固定顺序的 `pnpm i`、`pnpm build`、`pnpm -r build-check`、若干 dist 检查、`pnpm lint`、`pnpm test`。他们写：skill 编码「什么叫已验证」，`AGENTS.md` 让这个定义可执行。

JavaScript 仓还有 `$changeset-validation`。`packages/` 或 `.changeset/` 有改动时，模型不能只跑测试：要创建或更新正确的 changeset，校验 bump 级别，并确认它真的对得上 diff。规则写在共享 prompt 里，本地和 GitHub Actions 用同一套逻辑。仓内政策包括：已有分支 changeset 就更新它、不要另开一份；摘要保持 Conventional Commit 风格的一行；1.0 之前普通功能避免 major；显式标成预览且不改既有行为的可按 patch。这是他们写下的政策，不是我审过的发布记录。

`$openai-knowledge` 被写成官方 Docs MCP 的薄封装：碰到 Responses API、工具、流式、Realtime、MCP 这类面，不要靠记忆答，而要查当前文档。`$pr-draft-summary` 只在实质工作收尾、且改动够大时触发，自动收集分支名、工作树、变更文件、diff 统计和近期提交，产出分支名建议、PR 标题和草稿说明。输出格式被他们故意写得很硬。

### description 是路由契约，脚本承接确定性

`SKILL.md` 文首的 `description` 被写成路由契约，不是文风问题。Agent Skills 规范要求 `name` 和 `description` 作为启动时加载的元数据；整份正文和 scripts、references、assets 要等 skill 被激活才加载。Codex 侧和托管 shell 侧的文档也被他们引来支持同一说法。

他们用 `code-change-verification` 和 `pr-draft-summary` 对比「太含糊」和「更好」的 description。更好的那一版要说清三件事：做什么、何时触发、输出是什么。实践结论是：路由不稳时，先修元数据，再加代码。

接下来拆模型和脚本。可靠的分法是：解释、比较、报告留给模型；确定性、反复出现的壳工作放进 `scripts/`。模型适合读源码推断意图、对照日志、判断发布 diff 里有没有真实兼容风险、写出维护者能执行的说明。脚本适合按固定顺序跑验证、起示例并收日志、取上一个 release tag、提供 `start`/`stop`/`status`/`logs` 这类助手命令。若模型每次都要重新发现同一段壳配方，通常说明它该变成脚本。

### 集成测试、发布检查、CI 与 PR 审

示例验证先有 runner，再收成 skill。他们先做了非交互跑示例的基础：自动回答常见提示、在支持处自动批准 HITL/MCP/`apply_patch`/shell、把还不适合自动化的示例放进 auto-skip 名单、写结构化日志、生成 rerun 文件。Python 仓的 `examples-auto-run` 包住 `uv run examples/run_examples.py ...`；JavaScript 仓先做构建检查，再以 auto 模式跑 `pnpm examples:start-all`。验证质量的关键一步是：runner 保存每个示例的 stdout/stderr，再让 Codex 逐个对照源码与注释推断意图，而不是只看退出码。JavaScript 仓另有 `integration-tests`：发到本地 Verdaccio，再在 Node.js、Bun、Deno、Cloudflare Workers 和 Vite React 应用里装跑，抓的是「发布后还能不能用」这一类问题。

发布准备两边都先找上一个 release tag，对最新 `main` 做 diff，再让 Codex 查：公开 API 与用户可见行为的向后兼容、回归、缺迁移说明或发布说明的地方，并给出整体是否可发的判断。页面摘了 openai/openai-agents-python#2480 的一段：总评可以是绿灯，但仍点名 Python 3.9 弃用与发布说明跟进。门禁逻辑是从「可以发」起，只有 diff 给出具体证据才改成阻塞，且阻塞必须带解锁清单。

本地流程稳定后，再用 Codex GitHub Action 进 CI。他们对公开仓强调触发设计：限制谁能启动、偏好可信事件或显式批准、消毒来自 PR/提交/议题/评论的 prompt、保护 `OPENAI_API_KEY`、把 Codex 放在 job 末步。若流程能写仓库、又吃不信任的公开输入，风险通常在触发、输入处理和权限，而不只在 skill 正文。

Codex GitHub PR 自动审被写成吞吐的另一半。对直白的程序错误、回归和缺测，把 Codex 当常规审路径，在他们的实践里已经够稳。人审仍必要的，是「几种都合理的选项里选哪一个、怎样上线」：API 或架构取舍、影响产品预期或兼容承诺的行为变化、命名与迁移沟通、跨维护者对齐的范围与排序。`AGENTS.md` 也可以写清正确性审要看什么。这是他们的分工，不是一条「机器可以取代所有审」的普遍结论。

收束句是：skills 最好成为仓库日常工作装置的一部分。`AGENTS.md` 说哪些流程必做；`description` 说何时路由进去；`scripts/` 承接确定性；模型承接依赖上下文的部分；本地站稳后再用 Action 送进 CI。

## 图解
{: #figure}

下面这张图只画这一页里反复出现的一层关系：元数据先路由，正文后加载，脚本跑确定性步骤，`AGENTS.md` 在开工前强制触发。它不是原文插图。

<figure class="diagram">
  <svg viewBox="0 0 720 420" width="100%" height="auto" role="img" aria-label="技能元数据路由、AGENTS强制触发与脚本执行的关系">
    <rect x="24" y="24" width="672" height="56" rx="8" fill="none" stroke="currentColor"/>
    <text x="40" y="58" font-size="16" font-family="sans-serif">开工前：AGENTS.md 里的 if/then（何时必须调用哪个 skill）</text>
    <rect x="24" y="108" width="200" height="88" rx="8" fill="none" stroke="currentColor"/>
    <text x="40" y="142" font-size="15" font-family="sans-serif">先看见</text>
    <text x="40" y="168" font-size="13" font-family="sans-serif">name + description</text>
    <rect x="260" y="108" width="200" height="88" rx="8" fill="none" stroke="currentColor"/>
    <text x="276" y="142" font-size="15" font-family="sans-serif">选中后再加载</text>
    <text x="276" y="168" font-size="13" font-family="sans-serif">SKILL.md 正文</text>
    <rect x="496" y="108" width="200" height="88" rx="8" fill="none" stroke="currentColor"/>
    <text x="512" y="142" font-size="15" font-family="sans-serif">需要时才跑</text>
    <text x="512" y="168" font-size="13" font-family="sans-serif">scripts / references</text>
    <path d="M224 152 H260" fill="none" stroke="currentColor" stroke-width="1.5"/>
    <path d="M460 152 H496" fill="none" stroke="currentColor" stroke-width="1.5"/>
    <rect x="24" y="228" width="320" height="96" rx="8" fill="none" stroke="currentColor"/>
    <text x="40" y="262" font-size="15" font-family="sans-serif">模型：对照日志、判兼容风险、写说明</text>
    <text x="40" y="288" font-size="13" font-family="sans-serif">依赖上下文，不适合每次重发明</text>
    <rect x="376" y="228" width="320" height="96" rx="8" fill="none" stroke="currentColor"/>
    <text x="392" y="262" font-size="15" font-family="sans-serif">脚本：固定顺序的验证与收集</text>
    <text x="392" y="288" font-size="13" font-family="sans-serif">确定性输出，失败要响、路径要固定</text>
    <path d="M360 196 V228" fill="none" stroke="currentColor" stroke-width="1.5"/>
    <text x="40" y="368" font-size="13" font-family="sans-serif">本地站稳后，同一套可用 Action 送进 CI；公开仓还要先钉触发与权限。</text>
    <text x="40" y="396" font-size="13" font-family="sans-serif">这张图不表示我跑过他们的 skill，也不表示 457 个 PR 是我统计的。</text>
  </svg>
  <figcaption>原创示意图。只根据上文「AGENTS.md 强制触发、description 先路由、正文与脚本后加载、模型与脚本分工」来画，不是 OpenAI 原文里的插图。原文的链接与命令留在官方页。</figcaption>
</figure>

## 对工程实践的意义
{: #practice}

这篇文章对工程实践的意义，是把「代理会写代码」收成「仓库里写明何时必须跑哪一套、怎样才算做完」。吞吐数字可以记，但可迁移的是结构：窄契约的 skill、靠前放置的强制触发、当作路由的 `description`、把反复壳命令沉进脚本、用同一套逻辑覆盖本地与 CI。缺了 `AGENTS.md` 那一层，skill 只是可选菜单；缺了脚本那一层，模型会反复重发明同一段命令。

另一条必须留住的限制是：他们把 Codex PR 自动审写成适合正确性与回归，不适合替代「几种合法方案里选哪一个」的人审。把这篇读成「维护可以无人」，不是原文的结论。发布检查也一样：绿灯仍可附带必须写进发布说明的风险点。

下面是我写的一个 ESP32 与 OCPP 例子，用来把「强制触发、窄契约、脚本承接确定性」放在充电桩固件维护上。它不是原文的例子。我没有在他们的 SDK 仓库里跑 skill，也没有在桩上试过。

若固件仓要把「改了 StartTransaction 解析就要验证」写成日常装置，可以有一个窄 skill：只在报文解析、状态机或 OCPP 回归测试改动时触发；`description` 写明触发面和输出是一份验证报告，而不是「有时帮忙看看」。`AGENTS.md` 里放一条靠前的规则：改了 `ocpp/` 或相关测试，必须先跑这个 skill；没通过不得把活标成完成。脚本固定跑单元测试和一组离线报文夹具，把日志写到已知路径；模型只负责对照「这次 diff 意图」和日志是否一致。发布前另有一个只读 skill：对比上一标签与当前分支，列出可能影响中央系统兼容的字段，不自动刷桩。

<p class="stop">停在这张边界上。这个例子不改固件，不编译，不给充电桩刷写，不打开串口，不让接触器吸合，不远程启动充电，也不向中央系统发送报文。那些是写入、远端和设备操作。真的把 skill 和 Action 装进固件仓，是下一步的本机或试验台执行，不在这一篇的演示里做。</p>

未验证的部分：我没有比较「只靠人口头提醒跑 make」和「AGENTS.md 强制 skill」哪一个更能先拦住桩上的解析回归。他们写的 457 个拉取请求和下载量，是 Agents SDK 两仓的数字，不能写成这只桩的维护速度。充电桩固件仓会不会同样有效，这一篇没有写。
