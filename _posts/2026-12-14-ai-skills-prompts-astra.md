---
layout: post
title: 技能描述要短，边界也要跟着模型改
date: 2026-12-14 08:00:00 +0800
category: ai
tags:
  - AI 工程图解
---

OpenAI 开发者博客写：换到更强的模型时，旧技能描述、`AGENTS.md` 和任务提示会把上下文撑满，也会把边界说得过死。作者主张先清这些旧脚手架。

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

文章标题是 *Rethinking skills and prompts for GPT-6 Astra*。作者是 Eric Provencher。页面日期写作 2026 年 9 月 11 日。官方页是 <https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra>。标签写 Codex。本篇不转载页面上的配图。

全文要解决的问题是：过去一年为了把模型推向好结果，仓库里堆了许多技能、`AGENTS.md` 和任务提示；模型变强以后，这些旧假设会占用上下文、互相打架，也会让对齐更好的模型在本来可以继续的地方停住。

这篇值得读，是因为它不是发布公告。它按顺序写了技能描述怎样写短、怎样做渐进披露、`AGENTS.md` 怎样按任务指向文档、决策边界怎样跟着模型改，以及怎样把完成条件写进请求。坏例子和好例子都留在下面。

用户没有提供全文。下面按我打开的这一页，依原文顺序做详细转述。短句里的专名保留原文写法。不是逐段完整翻译。我没有复测文中的 Codex 截断行为或 GPT-6 Astra 的默认停点。

我把这篇和本栏已读的几篇放在一起时的读法，先标在这里：先前写过 Skills 与 Agents SDK、shell 技巧、以及收容边界写在环境上。这一页谈的是：换更强模型时，技能和提示本身也要重审。这是我的对照，不是他们这篇的主张。

## 按原文顺序拆解
{: #reading}

### 旧脚手架会过期

页面开篇说：编码代理进步很快，最佳实践也在变。模型更有能力以后，过去需要很多扶持和脚手架的地方，不再同样需要。若过去一年一直用 Codex 这类代理，很可能为了把模型推向好结果，已经积累了许多说明。每次发布都值得重看这些假设；换到 GPT-6 Astra，更要重看。

这些说明可以是技能、`AGENTS.md`，也可以是你的任务提示。它们都在塑造模型怎样做活。

### 更好的技能

技能本质上是存成 Markdown 的提示，也可以打包资源和捆绑脚本。它们最有用的地方，通常是某个具体工作流，或使用某些应用时的指引。

人们现在默认往项目里塞很多技能。每个技能都有名称和描述，会装进模型的上下文，好让它知道何时用。可是许多描述太长；技能一多，Codex 就会开始缩短描述以塞进窗口。模型看到的每一条描述更少，更难判断该挑哪一项。

更糟的是，描述常常互相矛盾，或过分强调何时该用，于是模型会装进对当前任务没有帮助的说明。

常见做法是用 `$skill-creator` 来造技能。他们最近更新了它的指引，用来压住实践里见过的多种失败。

第一，技能描述要尽可能短，同时把适用时机说清楚。页面给的坏例子是：创建 and validate Postgres schema migrations. Use when working with databases, queries, models, or persistence. 好例子是：Create and validate Postgres schema migrations. Use when adding or changing a migration, or reviewing its rollout. 坏例子会把模型推向「凡是碰到数据库相关的事都用它」；好例子把它钉在迁移或评审上线。

第二，有用技能的一个关键标记是 progressive disclosure，渐进披露。读一份技能会占用上下文，让你更接近 compaction（压缩），也会塞进此刻用不上的指引。有多条工作流时，根文档做成最小路由，指向支撑文档和脚本。给模型够用的「往哪里看」，不要强迫它读此刻无关的东西。

第三，许多技能写成了详尽行程单或菜谱。模型更会处理细微和含糊以后，过度具体的指引反而会妨碍结果；过去它帮过忙，现在可能碍事。

仓库技能也会指导其他贡献者的代理，那些代理可能用不同模型。对 Sol 或 Luna 有帮助的指引，可能把 GPT-6 Astra 约束得过死，所以要考虑留下的说明会给哪些模型读。

### 及时的 AGENTS.md

因为 `AGENTS.md` 会在模型于仓库里工作时一直生效，应当经常重看每一条，问自己是否还需要。

要求每次编辑前先读一叠文档或整份仓库地图，对改一个错别字来说过重。GPT-6 Astra 能自己判断该读什么，不必被推着在每次改动前把整个项目过一遍。

页面给的坏例子是：Before every edit, read architecture.md, database.md, and deployment.md. 好例子是：Use architecture.md for service boundaries, database.md for schema changes, and deployment.md when preparing a deployment. 逼它每次编辑前读文件，是烧掉上下文、拖慢工作的办法。指向某些文档仍然有用，但要按情境。文档本身也要保持更新。

过去的模型需要鼓励才会跑测试、检查自己的工作。GPT-6 Astra 会自己做，同一套说明可能导致多余的测试。

GPT-6 Astra 细致，但对任务该做到哪里更犹豫。有时需要一点推动，让它继续。可以用 `AGENTS.md` 给某个你知道安全的工作流放行，例如本地测试套件。页面摘的一句是：本地测试用一次性夹具、没有生产访问；跑它们，修好因这次请求造成的失败，并重跑受影响的测试，不要每一步都问批准。

### 决策边界与坚持做完

要仔细看你怎样写边界。若以前的模型未经许可就替你做事，你可能加过强硬措辞，逼它先问。那可以有用；可是 GPT-6 Astra 作为他们对齐最好的模型，判断力更好，不知道安全就不会做——应当按这个来对待它。

若那些边界是为了防止其他模型走太远，而你现在换到 GPT-6 Astra，考虑改措辞：Astra 可能把话当真，在你其实希望它继续的地方停住。

若你习惯 GPT-5.6 Sol 接住请求后长跑，GPT-6 Astra 可能对何时停下更犹豫。它可能做到第一版实现就回来等你审，而后面还有活。

这时要在开始前定义完成。若任务包括把实现跑起来、查看结果、修失败处，就把这些写进请求。要求第一版实现后停下等审，会把模型拉向更早的停点；先核对那是不是你真正要做的决定。

若希望它在第一遍之后继续探索，说清楚要探索什么、停在哪里。

页面收束：新模型是清扫屋子的好时机，不必样样手翻；可以请 GPT-6 Astra 按这篇讨论做一次审计，然后去做你以前不敢尝试的事。这是页面的号召，不是我核过的审计脚本。

## 图解
{: #figure}

下面这张图只画这一页反复强调的一层关系：技能描述先装进上下文；描述过长会被截短；根技能只做路由，细节按需再读。它不是原文插图。

<figure class="diagram">
  <svg viewBox="0 0 720 300" width="100%" height="auto" role="img" aria-label="短描述进上下文，长正文按需再读">
    <rect x="40" y="40" width="200" height="100" rx="8" fill="none" stroke="currentColor"/>
    <text x="56" y="78" font-size="15" font-family="sans-serif">技能描述</text>
    <text x="56" y="104" font-size="13" font-family="sans-serif">短：何时用</text>
    <rect x="280" y="40" width="200" height="100" rx="8" fill="none" stroke="currentColor"/>
    <text x="296" y="78" font-size="15" font-family="sans-serif">模型上下文</text>
    <text x="296" y="104" font-size="13" font-family="sans-serif">描述过长会被截</text>
    <rect x="520" y="40" width="160" height="100" rx="8" fill="none" stroke="currentColor"/>
    <text x="536" y="78" font-size="15" font-family="sans-serif">选型</text>
    <text x="536" y="104" font-size="13" font-family="sans-serif">挑对的技能</text>
    <rect x="160" y="190" width="400" height="80" rx="8" fill="none" stroke="currentColor"/>
    <text x="176" y="226" font-size="15" font-family="sans-serif">根文档做最小路由</text>
    <text x="176" y="250" font-size="13" font-family="sans-serif">支撑文档与脚本：用到再读（渐进披露）</text>
    <path d="M240 140 L340 140" fill="none" stroke="currentColor" stroke-width="1.5"/>
    <path d="M480 140 L520 90" fill="none" stroke="currentColor" stroke-width="1.5"/>
    <path d="M360 140 L360 190" fill="none" stroke="currentColor" stroke-width="1.5"/>
  </svg>
  <figcaption>原创示意图。只根据上文「短描述进上下文、过长会被截、根文档路由、细节按需再读」来画，不是 OpenAI 原文里的插图。Sol、Luna、Astra 的名字是页面写下的，不是这张图测出来的。</figcaption>
</figure>

## 对工程实践的意义
{: #practice}

这篇文章对工程实践的意义，是把「换更强模型」收成一次可检查的清扫，而不是只换模型名。可迁移的是几条门：技能描述钉在何时用，不要钉在整片主题上；技能多了，描述会被截，互相打架的说明会装错；多工作流时根文档只做路由；`AGENTS.md` 按任务指向文档，不要每次编辑前强迫读全库；为弱模型写的硬边界，可能让更对齐的模型过早停下；完成条件要在开始前写清，否则第一版实现就会变成默认终点。

另一条必须留住的限制：页面写的是 Codex 与 GPT-6 Astra 语境下的提示卫生，不是「任意客户端已经替你删完旧技能」。Sol 或 Luna 上有用的细则，不能原样当成 Astra 的最优解。本地测试放行句是他们举的安全工作流例子，不能写成你的仓库已经没有生产访问。请模型按这篇做审计，是页面的建议，不是一份已发布的检查清单。

下面是我写的一个 ESP32 与 OCPP 例子，用来把「短描述、按需再读、完成条件先写」放在充电桩联调上。它不是原文的例子。我没有在 Codex 里跑过，也没有在桩上试过。

若固件仓要把「对照只读的 OCPP 1.6 报文夹具，核对 BootNotification 时间戳单位」收成技能，描述应写成何时用这份夹具核对，而不是「凡是碰到 OCPP 或数据库就用」。根 `SKILL.md` 只路由到夹具字段说明和只读脚本；大报文与 schema 细节用到再读。`AGENTS.md` 写：改夹具字段说明时读那一页；准备试验台部署时才读部署页；不要每次改注释都读三份。请求里写清完成条件：抽完单位字段、标出秒或毫秒、停在确认前，不改固件。

<p class="stop">停在这张边界上。这个例子不改固件，不编译，不给充电桩刷写，不打开串口，不让接触器吸合，不远程启动充电，也不向中央系统发送报文。那些是写入、远端和设备操作。真的在 Codex 里重写技能描述，是下一步的本机执行，不在这一篇的演示里做。</p>

未验证的部分：我没有比较「长描述堆满」和「短描述加路由」哪一个更能先保住这只桩的联调结论。页面里的坏例子与好例子是文档自己的字，不能写成这只桩已经写入的流程。充电桩固件仓会不会同样有效，这一篇没有写。
