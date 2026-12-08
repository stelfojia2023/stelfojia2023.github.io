---
layout: post
title: 技能管怎么做，壳管真执行，压缩管续跑
date: 2026-12-09 08:00:00 +0800
category: ai
tags:
  - AI 工程图解
---

OpenAI 这篇把长任务代理拆成三块：技能装可复用流程，壳提供真终端，服务端压缩保住长跑不断。难处不是再堆系统提示，而是让「怎么做」「在哪做」「怎么续」各归一层。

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

文章标题是 *Shell + Skills + Compaction: Tips for long-running agents that do real work*。页面挂在 OpenAI Developers 博客。第三方索引把它标为 Charlie Guo，日期 2026 年 2 月 11 日。我读的官方页是 <https://developers.openai.com/blog/skills-shell-tips>。文中的链接与命令留在那一页，本篇不转载截图。

全文要解决的问题是：代理从单轮助手，转成要读大数据、改文件、写应用的长任务时，系统提示会膨胀成脆弱的大文档；执行环境不稳；上下文一满就断。他们基于 Codex、内部实践，以及早期客户 Glean 的生产反馈，把三项原语放在一起讲：对齐 Agent Skills 开放标准的技能、可托管也可本地的壳工具、Responses API 里的服务端压缩。

这篇值得读，是因为它不是「我们发了三项功能」的发布公告。它按顺序写了：三项各自管什么；描述怎样当路由边界；负例怎样修误触发；模板为什么该塞进技能；长跑怎样从一开始就按容器复用和压缩来设计；何时显式点名技能；技能加开放网络为什么高风险；`/mnt/data` 怎样当交接面；组织级与请求级白名单怎样叠；以及三种可照着搭的构建模式。

用户没有提供全文。下面按我打开的这一页，依原文顺序做详细转述。短句里的专名保留原文写法。不是逐段完整翻译。我没有在他们的托管壳里复跑 Glean 的评测数字。

我把这篇和上一篇放在一起时的读法，先标在这里：上一篇谈的是仓库里用 `AGENTS.md` 强制调用 skills。这一页谈的是 API 侧怎样把技能、壳和压缩配成可续跑的长任务。这是我的对照，不是他们这篇的主张。

## 按原文顺序拆解
{: #reading}

### 三项原语各管一层

页面开头把长任务代理写成：读大数据集、更新文件、写应用。三项原语是：技能（skills），可挂进容器的可复用、可版本化说明；升级后的壳工具（shell），OpenAI 托管容器带受控上网，可装依赖、跑脚本、写报告等产物；服务端压缩（server-side compaction），自动压缩长对话，避免撞上上下文上限。文档和 API 参考各写一项；这篇专写非显而易见的搭配。

技能被写成「按需加载的流程」：一包文件加 `SKILL.md` 清单。平台先暴露 `name`、`description`、`path`；模型据此决定要不要调用；调用后再读全文。壳工具是「给代理的执行面」：可以是 OpenAI 托管容器，也可以是你自己执行的本地壳，语义相同。托管壳走 Responses API，带着有状态工作、工具调用、多轮续跑和产物。压缩有两种：流内自动的服务端压缩；以及你想自己决定时机时用的独立 `/responses/compact`。

他们写三样合在一起的理由：技能把稳定流程和例子挪出系统提示；壳给真执行环境；压缩保住长跑连续性。一起得到可重复工作流和真执行，却不必把系统提示做成易碎的巨文。

### 十条操作建议

第一，描述要写成路由逻辑，不是营销文案。它应回答：何时用、何时不用、输出与成功标准是什么。实用写法是在描述里放短的「Use when vs. don't use when」，并写具体输入、工具和预期产物。

第二，加负例和边界情况，减少误触发。一个反直觉的失败模式是：技能一可用，正确触发率反而先降。Glean 在定向评测里看到技能路由起初掉了约 20%，补上负例和边界后再拉回来。这是他们写下的数字，不是我复测的。

第三，模板和例子放进技能。不用时几乎不占上下文；触发时才加载。Glean 说这是生产里质量和延迟收益最大的一类做法之一。

第四，长跑从一开始就设计容器复用和压缩：同容器跨步复用依赖与中间文件；传 `previous_response_id` 续同一线程；把压缩当默认原语，不当急救。

第五，要确定性时，直接说「Use the \`skill-name\` skill」。默认由模型决定是否调用；生产合同清楚时，显式点名最简单。

第六，技能加开放网络是高风险组合。默认姿态：技能与壳可开；网络只在最小白名单、按请求、窄任务下开。

第七，把 `/mnt/data` 当产物交接面。工具写盘，模型对着盘推理，开发者从盘取回。

第八，白名单分两层：组织级设最大允许集合；请求级 `network_policy` 必须是其子集。请求带出组织白名单的域名会报错。

第九，认证调用用 `domain_secrets`，别让模型看见原始凭证。运行时模型只见占位符，边车只对批准目的地注入真值。

第十，同一套 API 可云可本地：技能两边都能用；壳可本地执行 `shell_call` 再回传输出；Agents SDK 也可插自己的壳执行器。实践环是：本地先快迭代，再迁到托管容器要隔离与可重复，技能保持不变。

### 三种构建模式与收束

模式 A：安装 → 拉取 → 写产物。最简单的托管壳用法：装库、调 API 或抓取、把报告写到 `/mnt/data/report.md`。关键是有可审的交接面。

模式 B：技能加壳，做可重复工作流。先把步骤、护栏、模板收进技能，再挂进壳环境，让代理按技能出产物。适合表格分析、数据清洗加摘要、周期性标准报告。

模式 C：技能当企业流程载体。Glean 的 Salesforce 向技能把评测准确率从 73% 提到 85%，首 token 时间降 18.1%。实务包括仔细路由、负例、技能内嵌模板。技能被写成活着的 SOP：组织变了就更新，代理按同一套执行。这些是页面写下的数字与说法。

收束句是：用技能编码「怎么做」；用壳执行「去做」；用压缩保住长跑连贯；本地迭代，托管求可重复；网络用两层白名单锁死，认证走 domain secrets。

## 图解
{: #figure}

下面这张图只画这一页里反复出现的一层关系：技能管流程，壳管执行，压缩管续跑，产物落到可取回的盘。它不是原文插图。

<figure class="diagram">
  <svg viewBox="0 0 720 400" width="100%" height="auto" role="img" aria-label="技能、壳与压缩如何分工并交接产物">
    <rect x="24" y="24" width="200" height="100" rx="8" fill="none" stroke="currentColor"/>
    <text x="40" y="64" font-size="15" font-family="sans-serif">Skills</text>
    <text x="40" y="90" font-size="13" font-family="sans-serif">name/description 路由</text>
    <text x="40" y="112" font-size="13" font-family="sans-serif">触发后再加载流程</text>
    <rect x="260" y="24" width="200" height="100" rx="8" fill="none" stroke="currentColor"/>
    <text x="276" y="64" font-size="15" font-family="sans-serif">Shell</text>
    <text x="276" y="90" font-size="13" font-family="sans-serif">装依赖、跑脚本</text>
    <text x="276" y="112" font-size="13" font-family="sans-serif">托管或本地执行</text>
    <rect x="496" y="24" width="200" height="100" rx="8" fill="none" stroke="currentColor"/>
    <text x="512" y="64" font-size="15" font-family="sans-serif">Compaction</text>
    <text x="512" y="90" font-size="13" font-family="sans-serif">压缩长对话</text>
    <text x="512" y="112" font-size="13" font-family="sans-serif">流内或显式调用</text>
    <path d="M224 74 H260" fill="none" stroke="currentColor" stroke-width="1.5"/>
    <path d="M460 74 H496" fill="none" stroke="currentColor" stroke-width="1.5"/>
    <rect x="140" y="168" width="440" height="88" rx="8" fill="none" stroke="currentColor"/>
    <text x="160" y="204" font-size="15" font-family="sans-serif">产物交接：/mnt/data（报告、清洗后的数据、表格）</text>
    <text x="160" y="230" font-size="13" font-family="sans-serif">工具写盘 → 模型对着盘推理 → 人从盘取回或送入下一步</text>
    <path d="M360 124 V168" fill="none" stroke="currentColor" stroke-width="1.5"/>
    <text x="40" y="304" font-size="13" font-family="sans-serif">网络：组织白名单 ⊇ 请求白名单；认证用 domain_secrets，模型不见原始密钥。</text>
    <text x="40" y="332" font-size="13" font-family="sans-serif">要确定性时，显式点名技能；不要只靠营销式 description。</text>
    <text x="40" y="360" font-size="13" font-family="sans-serif">这张图不表示我跑过托管壳，也不表示 73%→85% 是我测的。</text>
  </svg>
  <figcaption>原创示意图。只根据上文「技能路由、壳执行、压缩续跑、盘上交接、两层白名单」来画，不是 OpenAI 原文里的插图。原文的链接与命令留在官方页。</figcaption>
</figure>

## 对工程实践的意义
{: #practice}

这篇文章对工程实践的意义，是把长任务从「再写长一点的系统提示」收成三层：流程进技能，执行进壳，连续性进压缩。可迁移的是结构：描述当路由、负例修误触发、模板只在触发时加载、产物落到固定盘路径、网络与密钥分层锁死。缺了壳，技能只是说明书；缺了压缩，长跑仍要人手动切上下文；缺了负例，技能菜单越大，路由越容易乱。

另一条必须留住的限制是：技能加开放网络被他们明确标成高风险。把这篇读成「给代理全网上网再挂技能」，不是原文的结论。显式点名技能，也只适用于合同已经清楚的生产流，不是取消路由设计。

下面是我写的一个 ESP32 与 OCPP 例子，用来把「技能管流程、壳跑脚本、产物落盘」放在充电桩报文回归上。它不是原文的例子。我没有在他们的托管壳里跑过，也没有在桩上试过。

若固件仓要把「对照夹具报文，出一份只读回归报告」做成可续跑任务，可以有一个窄 skill：描述写明只在解析、状态机或 OCPP 夹具改动时用，并写「不要在纯文档改动时调用」。壳里跑固定顺序的离线夹具脚本，把结构化日志写到约定目录（对应他们的 `/mnt/data` 交接面）。长跑若要分多步，复用同一环境并保留上一轮响应 id，让压缩处理对话膨胀。需要调内部制品库时，只用请求级白名单里的那一个域名，密钥走注入，不进提示。

<p class="stop">停在这张边界上。这个例子不改固件，不编译，不给充电桩刷写，不打开串口，不让接触器吸合，不远程启动充电，也不向中央系统发送报文。那些是写入、远端和设备操作。真的把技能和壳接到固件仓，是下一步的本机或试验台执行，不在这一篇的演示里做。</p>

未验证的部分：我没有比较「只把流程写进系统提示」和「技能加壳加压缩」哪一个更能先拦住桩上的解析回归。他们写的 Glean 准确率与延迟数字，是 Salesforce 向技能的评测，不能写成这只桩的回归速度。充电桩固件仓会不会同样有效，这一篇没有写。
