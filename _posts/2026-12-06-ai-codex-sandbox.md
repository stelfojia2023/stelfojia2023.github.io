---
layout: post
title: 沙箱留在原环境里，先收文件和网络
date: 2026-12-06 08:00:00 +0800
category: ai
tags:
  - AI 工程图解
---

OpenAI 这篇讲 Codex 怎样在你现有的电脑环境里跑命令，同时用权限配置把文件系统和网络收在你定的边界内。它要解决的是：代理最常做、也最危险的事，就是在你的机器上执行命令。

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

文章标题是 *Inside the Codex sandbox*。页面日期是 2026 年 11 月 18 日。署名作者是 Michael Bolin，身份写的是 Member of Technical Staff。致谢写了 David Wiesen、Charlie Weems、Viyat Bhalodia 和 Fotis Chantzis。我读的官方页是 <https://openai.com/index/inside-the-codex-sandbox/>。文中的示意图和代码留在那一页，本篇不转载原图。

全文要解决的问题是：Codex 经常在你的电脑上跑命令。训练和对齐是一层保护，还不够。他们在代理脚手架里加了沙箱，让命令留在你已经配好的环境里，但读写哪些文件、能不能上网，由权限配置决定。

这篇值得读，是因为它不是「我们有沙箱了」的发布公告。它把默认边界、为什么不把计算搬进虚拟机或容器、命令怎样被换进沙箱、企业怎样用更高优先级的要求收紧配置，以及 macOS、Linux、Windows 各自用什么机制落地，按这个顺序写完。`:workspace` 默认可写工作区、`.git` 与 `.codex` 只读、默认断网、`node_modules/prettier` 仍可能在沙箱外被编辑器执行，都是正文写明的条件和限制，不能挪去当别的产品的保证。

用户没有提供全文。下面按我打开的这一页，依原文顺序做详细转述。短句里的专名保留原文写法。不是逐段完整翻译。我没有复现他们的沙箱，也没有在本机跑文中的命令。

我把这篇和上一篇放在一起时的读法，先标在这里：上一篇谈的是评测要把终态和轨迹分开看。这一页谈的是命令真正执行时，文件系统和网络的边界由谁强制。这是我的对照，不是他们这篇的主张。

## 按原文顺序拆解
{: #reading}

### 默认边界：能干活，但先收紧

他们写，OpenAI 对代理防护采取纵深防御。训练和对齐是基础；Codex 这种代理脚手架再加一层。沙箱限制程序运行时能碰到什么。整理照片时，可以让命令改 `~/Pictures`、同时禁止上传。做代码审查时，可以允许查在线文档、同时让源码只读。用户通过 permission profile（权限配置）规定这一场会话的文件和网络限制。

他们的原则是：默认偏保守，但仍要能做有意义的工作。以 Git 仓库为工作区根时，内置的 `:workspace` 配置是：

- 工作区里可以写。`.git`、`.codex` 这类目录只读。这样改源码不必每一步都请示，但不能直接改 `.codex/config.toml`，也不能改 `.git/hooks` 里的 Git 钩子。
- 读取比较宽，仍受用户自己的操作系统权限约束。编译器、运行时和构建工具要用仓库外面的 SDK、库和配置。若把读取也锁在工作区里，很多日常流程会断。代价是：机器上别处的敏感文件，例如带 API 密钥的配置，仍可能被读到。
- 默认关闭网络。这挡住直接把读到的数据传到外部，也挡住合法的下载依赖。要下载，就得另外给权限。

这些限制挡住一大类坏事，但坏事仍可能发生。例如代理把恶意代码写进本地已安装的包，如 `node_modules/prettier`。`node_modules` 常被 Git 忽略，`git status` 上看不到。若编辑器在保存时跑的就是这份 Prettier，保存一下就会在 Codex 沙箱外面执行那段代码。所以他们仍说纵深防御：沙箱限制命令能碰到什么，训练和对齐则帮助模型按用户意图使用这份权限。企业里怎样再和别的保护叠在一起，他们指向 Codex security cookbook，本篇不展开那一页。

### 不换环境，用操作系统把命令圈住

虚拟机和容器是常见隔离办法。Codex 不把计算搬去另一套环境，而是用各平台的沙箱设施，去约束已经在用户环境里跑的命令。很多人的笔记本是随时改的专用开发环境。把它重做成 Docker 镜像要费事，有些流程还依赖必须在宿主机上跑的工具。

他们的例子是在 Mac 上做 iOS 应用。若把 Codex 放进 Docker，它跑不了由 Mac 原生可执行文件组成的 iOS 构建工具链，也启动不了 iPhone 模拟器。也可以把构建和模拟器委托回 Mac 宿主机，但那些操作就在容器沙箱外面，还得另做限制。他们选择把力气花在各操作系统自己的沙箱上，让 Codex 留在最适合这件事的环境里。

脚手架把这些机制收成跨 macOS、Windows、Linux 的同一套 API。调用时给出命令和一份权限配置。若配置只允许有限的网络，调用方还必须提供一个网络代理去执行那些限制。文中给出的是简化后的 API：`spawn_command_under_sandbox` 接收程序和参数、当前目录、环境变量、权限配置，以及可选的网络代理，返回一个 `Child` 句柄，供脚手架等待结束。子进程继承父进程的沙箱约束，所以整棵进程树都受限制，包括比原进程活得更久的后代。

### 脚手架怎样把沙箱套到命令上

他们回指 *Unrolling the Codex Agent Loop*：脚手架负责执行模型生成的工具调用。编码任务里最常用的是 shell 工具，像人在 Bash 里敲命令一样。他们用一次性的 `exec_command` 说明没有沙箱时会怎样：用 `subprocess.Popen` 启动 shell，工作目录默认是这一轮的当前目录，把标准错误并进标准输出，再按超时收集输出和退出码。说明性代码里 `timeout_ms` 的默认值写成 `10_000`。这是他们标成说明用的简化实现，不是我在仓库里核过的生产常量。

要加沙箱，就把 `Popen` 换成 `spawn_command_under_sandbox`，并传入权限配置和需要时的网络代理。

`exec_command` 还允许模型为单条命令请求不同权限，但是否批准由脚手架决定。字段 `sandbox_permissions` 有三档，默认 `use_default`：

- `use_default`：用这一轮的默认沙箱配置。
- `with_additional_permissions`：请求在沙箱内扩大网络或文件系统访问。细项在 `additional_permissions`。
- `require_escalated`：请求在沙箱外执行，并带一条给用户看的 `justification`。

脚手架按用户偏好决定。例如直接问用户，或交给 auto-review。批准之后，才把相应的权限配置和网络代理传进执行函数。shell 工具是这套 API 的主要使用者；读文件、改文件也会复用同一套沙箱设施。`codex sandbox` 命令则让你在代理会话之外，用同一机制跑自己的工具。

### 配置怎样一层层叠，又怎样被企业卡住

具名的权限配置可以在项目之间复用，写在 `config.toml` 的 `[permissions]` 下。他们举的 `dev` 配置用 `extends = ":workspace"` 继承内置配置，再给 `~/build-cache` 写权限，并把工作区里的 `.devcontainer`、`.vscode` 设为只读，把 `**/*.env` 和 `secrets` 设为 `deny`。文件项只有三种：`read`（只读）、`write`（读和写）、`deny`（完全挡住）。

`:workspace_roots` 是相对每个工作区根的规则。Codex CLI 默认把当前目录当作唯一的根；ChatGPT 桌面应用用的是项目的源码文件夹。每条规则会套到每一个根上。`dev` 还会从 `:workspace` 继承 `.agents`、`.aws`、`.codex`、`.git` 为只读。

网络大致三档：全部关掉（`:workspace` 的默认）、完全直接访问（`:danger-full-access` 的默认）、或者只走代理，由配置里的域名规则决定放行什么。要给 `dev` 直接联网，把 `permissions.dev.network.enabled` 设为 true，且代理没开时，这就是完整网络。要限制域名，就打开代理并写规则，例如允许 `*.openai.com`、`localhost`、`127.0.0.1`、`::1`，拒绝 `evil.example`。精确名和通配都支持，显式拒绝优先于允许。没匹配上的域名要批准，或被挡住。文中有一条限制必须留住：若本地配置和管理要求都没有打开代理，这份配置允许直接联网，域名规则不会被执行。`network_proxy = true` 写在配置里，并不自动等于规则已经生效。

个人可以有跨项目的默认，再对某个信任的项目覆盖。企业管理员还可以用 `requirements.toml` 约束用户能改什么。来源包括系统文件和云端策略。常见写法是 `allowed_permission_profiles`：例如云端要求把默认设为 `:read-only`，明确禁止 `:danger-full-access`。云端要求优先于 `/etc/codex/requirements.toml`，所以后者不能把上面那条 `false` 翻回来。没写到的条目，例如没写 `:workspace`，可以由另一层要求补上。最终合并表里值为 `false` 或根本没有的配置，不可用。配置合并的规则是：多层 `config.toml` 里，表会递归合并，冲突时高优先级获胜；数组则整段替换，不逐项合并。所以文件路径和域名用表，团队才能只改自己的几条，并自动继承组织基线里的其余条目。

### `codex sandbox`，以及它默认不包住的 MCP 服务

`codex sandbox` 按配置里的权限配置跑任意命令，常用来试这套限制是不是真能挡住它该挡的行为。他们的例子是：假定 `.vscode` 已经存在，用 `dev` 去写 `.vscode/settings.json`，把保存时的格式化指到一份恶意 Prettier。在 macOS 上失败信息是 `bash: .vscode/settings.json: Operation not permitted`。`codex sandbox` 默认把当前目录当成工作区根。这套机制可以脱离代理会话，用同一套配置语言和各平台的强制手段，去约束你自己的工具启动的命令。

接着是一个反例：在 `config.toml` 里配置的 stdio MCP 服务器，脚手架不会去沙箱化启动它的那条命令。Codex 无法可靠推断这台服务器需要哪些文件或网络，套上默认配置可能把本来合法的配置弄坏。他们用 `@modelcontextprotocol/server-memory` 说明：直接 `npx` 启动时，它拥有运行 Codex 的用户的同样权限，可以写文件、发网络请求，过宽。收紧的办法是另写一份 `memory-mcp`：根目录只读，`~/.npm` 和 `~/mcp-data` 可写，网络关掉；再把启动命令改成 `codex sandbox --permission-profile memory-mcp` 去包住 `npx --offline`。沙箱能写数据目录，但不能创建它，所以要先 `mkdir -p ~/mcp-data`，并在有网络时把固定版本的包装进 npm 缓存。这是他们写的收紧步骤，不是我执行过的安装。

### 三套操作系统怎样执行同一份配置

实现把权限配置变成操作系统强制的限制。网络代理的请求处理和策略逻辑三套系统共用；代理怎样接进沙箱，则按系统分开。

代理在 Codex 仓库的 `codex-network-proxy` 里，脚手架当库来用，也可以建成单独的命令行。启用时默认同时开 HTTP 代理和 SOCKS5 代理，地址通过环境变量交给被沙箱启动的进程，包括 `HTTP_PROXY`、`HTTPS_PROXY`、`ALL_PROXY`，以及一些应用自己认识的变量，例如 `PIP_PROXY`。他们承认不是所有程序都遵守这些变量。程序若直接连外部主机，就由操作系统的沙箱规则挡住。没匹配允许或拒绝的域名，代理可以先挂起请求，交给脚手架批准：直接问用户，或走 auto-review。顺序有一条必须留住：连 DNS 查询都可能把信息编进主机名泄漏出去，所以代理先判定允许或已批准，再解析主机名。宽泛的通配，或能访问 DNS 服务，仍可能留下基于 DNS 的外传。这是他们写下的剩余通道，不是我测出来的。

macOS 用 Seatbelt，苹果内核执行的沙箱。策略用 Sandbox Profile Language（SBPL）写，经 `/usr/bin/sandbox-exec` 调用。基础配置从 `(deny default)` 起，出站连接除非显式允许，否则保持被拒。文中的例子把本地 HTTP 代理写成 `localhost:3128`，SOCKS 写成 `localhost:8081`，并说明这是启用代理时注入的规则示例。Codex 从一份基础策略拼出 `sandbox-exec` 的参数，再用权限配置和其他上下文改成完整配置。他们写，生成正确的 SBPL 很难，因为苹果不向第三方文档化这门语言；`man sandbox-exec` 写着该命令已废弃，`sandbox_init()` 也是。尽管如此，macOS 仍在 `/usr/share/sandbox` 提供 Seatbelt 配置，Chrome 和 Chromium 等第三方软件仍依赖它。他们计划在可预见的将来继续用 Seatbelt。

Linux 用 bubblewrap（`bwrap`）加 seccomp-bpf。内部助手叫 `codex-linux-sandbox`。需要文件系统隔离或代理路由时，它用 `bwrap` 做初始环境，再在里面启动 `codex-linux-sandbox --apply-seccomp-then-exec`，在跑用户命令前加上系统调用过滤。文件视图用 `--bind`（可写）、`--ro-bind`（只读），以及把目录或文件设成不可访问的参数组合。拒绝用的通配要在每次启动前展开成具体路径；命令跑起来之后，新出现的匹配路径不会自动补进这次限制。还用 `--unshare-ipc`、`--unshare-pid` 隔开别的资源。网络关掉或必须走代理时传 `--unshare-net`，另开网络命名空间，再用 seccomp 限制网络相关系统调用和套接字族。过滤器按所需规则动态编译，加在沙箱里的启动进程上，于是整棵进程树继承。为了在没有提权的情况下使用 seccomp，启动进程设置 `no_new_privs`。这个标志会传给子进程，阻止它们通过 setuid 一类程序再拿到更多权限。网络完全关掉时，会挡住 `connect`、`bind` 等一批调用。代理启用时，允许 IP 套接字以便连到沙箱内的 TCP 监听，但默认挡住单独创建 Unix 域套接字，以免无意碰到宿主机资源。Codex 自带一份 `bwrap`，以免用户没装；若 `PATH` 上有兼容的系统 `bwrap`，则优先用它。他们写，有些发行版默认关掉用户命名空间，却对系统自带的 `bwrap` 开例外。

Linux 上连代理比 macOS 多一跳。同一条 Codex 线程里可以共用一个代理实例。每个沙箱的网络命名空间要够到它：沙箱里建一个回环 TCP 监听，沙箱外的进程接受连接并转发到代理。启动 `bwrap` 前，`codex-linux-sandbox` 建一对 Unix 套接字当控制通道并 fork；子进程留在外面等文件描述符。父进程 `exec` 成 `bwrap`。沙箱里的第二次调用建好监听后，把描述符交出去，两边再关掉控制通道。然后设置 `HTTP_PROXY` 等变量，应用 seccomp，再执行用户命令。外面的进程为每条连接打开到配置代理的连接，双向转发。macOS 的 Seatbelt 允许命令直接连宿主机回环上指定的端口；Linux 的命令连的是自己命名空间里的监听，由外面的进程转发。这是他们写的结构，我没有在 Linux 上复现。

Windows 一节写：今年早些时候他们做过一版沙箱并另文写过。之后微软发布了 MXC，以及操作系统里新的进程隔离能力。他们正在用 MXC 换掉现有的 Windows 沙箱。MXC（Microsoft eXecution Container）是微软的沙箱化代码执行系统，后端可以跨 Windows、Linux 和 macOS。Codex 在兼容的 Windows 设备上用基于 MXC 的沙箱，以原生进程隔离限制命令，仍留在用户现有环境里。换掉旧实现，是为了去掉这些限制：安装时要管理员权限、ACL 检查和设置又贵又慢、宿主机上留下持久状态（ACL、防火墙规则、沙箱用户、控制面文件）。MXC 用一份 JSON 配置。Codex 用 MXC SDK 组执行请求，里面有命令、工作目录、环境和权限，权限覆盖文件、网络，以及桌面、剪贴板等 Windows 资源。

他们为兼容和安全固定了几项：允许读注册表，保留 PowerShell 启动时需要的 Win32k 和桌面访问；关掉剪贴板、输入注入，以及桌面和系统设置控制；并防止 MXC 退回去改宿主机的文件系统权限。文件和网络规则从权限配置翻译过去。文中用前面的 `dev` 配置，并假定机器只有 `C:`、`D:`、`Z:`，工作区是 `C:\work\demo`，家目录是 `D:\Users\dev`。这是假定出来的例子，不是一台真实机器的清单。MXC 的文件策略默认拒绝，所以 Codex 给本地盘符根加上只读，以提供这份配置允许的宽读取；这些只读授权递归生效，仍受用户已有的操作系统权限约束。可写的盘符根授权不递归，所以要展开成该盘上已经存在的直接子项。更具体的路径覆盖祖先：`C:\` 只读时，`C:\work\demo` 仍可写，而 `C:\work\demo\.git` 仍只读。同一路径若有不同拼写或符号链接、联接，取更严的一档：拒绝优先于只读，只读优先于读写。拒绝用的通配同样要在启动前展开成具体路径，运行中新出现的匹配不会自动加入。域名规则仍由沙箱外的共用代理执行；MXC 挡住直接的外部连接，允许连宿主机回环，包括连代理。其他本地服务仍可到达。

三套系统最后收在同一句：脚手架用同一套沙箱 API，按权限配置启动命令；各平台负责把限制装上去。

### 他们把沙箱当成可再用的零件

写代码、执行代码，让代理能解决软件开发以外的问题。Codex 沙箱让他们在用户现有环境里使用这种能力，同时把文件和网络访问写成明确限制。它是脚手架里可再用的零件，`codex sandbox` 则把它交给你自己的工具。他们写，接下来想让更多工具和环境都能实际用上沙箱：权限更好配，并使用操作系统新提供的保护。目标是扩大代理能做的事，同时让人控制它们能碰到什么。

## 图解
{: #figure}

下面这张图只画一处关系：一份权限配置怎样进入同一套启动函数，再落到操作系统的强制手段；网络要么被拒绝，要么先经过代理。箭头不表示我测过拦截率。`10_000`、`3128`、`8081` 以及盘符例子，都是正文里说明性片段中的数字，不是这张图算出来的。

<figure class="diagram">
  <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 520" width="100%" role="img" aria-labelledby="diagram-title diagram-desc">
    <title id="diagram-title">权限配置进入沙箱，操作系统强制文件与网络边界</title>
    <desc id="diagram-desc">上方权限配置进入启动函数。中间分出三套操作系统强制。下方文件结果与网络代理并列，并标出默认、追加权限和沙箱外执行三档由脚手架决定。</desc>
    <rect x="0" y="0" width="720" height="520" fill="transparent"/>
    <rect x="36" y="20" width="300" height="78" rx="8" fill="none" stroke="currentColor"/>
    <text x="52" y="50" font-size="15" font-family="sans-serif">permission profile</text>
    <text x="52" y="74" font-size="13" font-family="sans-serif">read / write / deny；网络三档</text>
    <rect x="380" y="20" width="304" height="78" rx="8" fill="none" stroke="currentColor"/>
    <text x="396" y="50" font-size="15" font-family="sans-serif">spawn_command_under_sandbox</text>
    <text x="396" y="74" font-size="13" font-family="sans-serif">命令、目录、配置、可选代理</text>
    <path d="M336 59 H380" fill="none" stroke="currentColor" stroke-width="1.5"/>
    <rect x="36" y="140" width="200" height="72" rx="8" fill="none" stroke="currentColor"/>
    <text x="52" y="172" font-size="15" font-family="sans-serif">macOS Seatbelt</text>
    <text x="52" y="194" font-size="13" font-family="sans-serif">deny default</text>
    <rect x="260" y="140" width="200" height="72" rx="8" fill="none" stroke="currentColor"/>
    <text x="276" y="172" font-size="15" font-family="sans-serif">Linux bwrap</text>
    <text x="276" y="194" font-size="13" font-family="sans-serif">加 seccomp</text>
    <rect x="484" y="140" width="200" height="72" rx="8" fill="none" stroke="currentColor"/>
    <text x="500" y="172" font-size="15" font-family="sans-serif">Windows MXC</text>
    <text x="500" y="194" font-size="13" font-family="sans-serif">正在替换旧沙箱</text>
    <path d="M532 98 V140" fill="none" stroke="currentColor" stroke-width="1.5"/>
    <rect x="36" y="252" width="300" height="78" rx="8" fill="none" stroke="currentColor"/>
    <text x="52" y="284" font-size="15" font-family="sans-serif">文件系统结果</text>
    <text x="52" y="308" font-size="13" font-family="sans-serif">工作区可写；.git 等只读</text>
    <rect x="380" y="252" width="304" height="78" rx="8" fill="none" stroke="currentColor"/>
    <text x="396" y="284" font-size="15" font-family="sans-serif">网络</text>
    <text x="396" y="308" font-size="13" font-family="sans-serif">拒绝，或先过代理再解析</text>
    <path d="M136 212 V252" fill="none" stroke="currentColor" stroke-width="1.5"/>
    <path d="M532 212 V252" fill="none" stroke="currentColor" stroke-width="1.5"/>
    <rect x="36" y="368" width="648" height="72" rx="8" fill="none" stroke="currentColor"/>
    <text x="52" y="398" font-size="15" font-family="sans-serif">脚手架决定三档：默认、沙箱内追加、沙箱外执行</text>
    <text x="52" y="422" font-size="13" font-family="sans-serif">子进程继承边界。被 Git 忽略的本地包仍可能在沙箱外被别的程序执行。</text>
    <text x="36" y="468" font-size="13" font-family="sans-serif">正文：显式 deny 优先于 allow。命令启动后，新出现的通配匹配不会自动补进这次限制。</text>
    <text x="36" y="492" font-size="13" font-family="sans-serif">代理没被配置或管理要求打开时，域名规则不生效，配置允许直接联网。</text>
  </svg>
  <figcaption>原创示意图。只根据上文「权限配置经同一启动函数，落到各操作系统的文件与网络强制」来画，不是 OpenAI 原文里的插图。原文的图留在官方页。</figcaption>
</figure>

## 对工程实践的意义
{: #practice}

这篇文章对工程实践的意义，是把「代理可以在我机器上跑命令」拆成可配置、可强制的两道边界：哪些路径能读、能写、必须拒绝，以及网络是关掉、直连，还是先过代理。默认的 `:workspace` 不是把机器封死。它允许工作区内写、允许较宽的读、默认断网，并且明确留下读到仓库外密钥、以及改动被忽略的本地包这两类剩余风险。企业要收紧，靠的是更高优先级的 `requirements.toml`，不是靠用户自己的配置文件保证不会被放宽。MCP 服务器默认不进这道沙箱，若要收，得单独包一层，并先备好它真正需要的目录和缓存。

下面是我写的一个 ESP32 与 OCPP 例子，用来把「工作区可写、网络默认关、沙箱外仍可能执行」放在充电桩固件仓库上。它不是原文的例子。我没有用 `codex sandbox` 跑过这条命令，也没有在桩上试过。

若代理被要求改接触器吸合后的状态上报，`:workspace` 这类边界允许它改仓库里的固件源码，同时把 `.git` 和 `.codex` 保持只读，并默认不让命令连上中央系统或桩的 OCPP 地址。向串口或烧录器写数据，是工作区以外的写。按正文对 `:workspace` 的描述，这类写不在默认允许之内，除非这一条命令被批准为追加权限或沙箱外执行。和 `node_modules/prettier` 同类的剩余风险是：仓库里被 Git 忽略的本地烧录脚本若被改掉，用户稍后在沙箱外自己运行它，限制就不再包住那一次运行。域名规则只有在代理真被打开时才生效；只在配置里写「只允许桩的测试域名」，并不能单独当成已经断网。

<p class="stop">停在这张边界上。这个例子不改固件，不编译，不给充电桩刷写，不打开串口，不让接触器吸合，不远程启动充电，也不改桩上的配置。那些是写入和设备操作。真的用 <code>codex sandbox</code> 去包住烧录命令，是下一步的本机执行，不在这一篇的演示里做。</p>

未验证的部分：我没有比较「默认断网」和「代理只放行测试域名」哪一个更能先拦住误连中央系统。他们写的 Seatbelt、bubblewrap 和 MXC，不能写成这只桩的通信条件。充电桩上会不会同样有效，这一篇没有写。
