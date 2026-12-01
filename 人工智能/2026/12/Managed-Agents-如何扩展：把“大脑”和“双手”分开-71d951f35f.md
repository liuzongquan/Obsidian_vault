---
title: "Managed Agents 如何扩展：把“大脑”和“双手”分开"
source: "山行AI"
category: "人工智能"
score: 78
published: "2026-12-01T12:46:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU2NzkxNDY0Ng==&mid=2247491339&idx=1&sn=290838c20ccbb508e122edd03fa95156"
tags: ["Managed Agents", "Claude", "Harness"]
---

# Managed Agents 如何扩展：把“大脑”和“双手”分开

编译Anthropic工程博客，讲述Managed Agents将会话、运行框架与沙箱解耦以托管长程智能体。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU2NzkxNDY0Ng==&mid=2247491339&idx=1&sn=290838c20ccbb508e122edd03fa95156)

## 内容

山行AI 2026-12-01 12:46 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4a8fb8ed&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FWHl70lu0cr7caPFnlMgTVeeTKGy2SC1kndStuaiaajEWudn54cajMPlVUrcia68HiaG6bbkiczicXtZkrOiauYWBWsq11dJfNhJVWhGCNTSCicEFOU%2F0%3Fwx_fmt%3Djpeg)

Anthropic 工程团队 · 2026 年 4 月 8 日从这里开始使用 Claude Managed

我们的工程博客一直在讨论，怎样构建有效的智能体[2]，又该怎样为长时间运行的任务[3]设计运行框架[4]（harness）。这些工作有一个共同点。每个运行框架都包含设计者对 Claude 还有哪些事做不到的判断。模型会进步，这些判断也会过时[5]，值得经常回头检查。

举个例子。我们在之前的工作[3]中发现，Claude Sonnet 4.5 察觉到上下文即将用尽，就会提前结束任务。这种行为有时被称作“上下文焦虑”。我们在运行框架里加入上下文重置来解决这个问题。后来我们把同一套框架用在 Claude Opus 4.5 上，发现模型已经没有这种行为了。重置反倒成了累赘。

我们预计运行框架还会演变，于是做了 Managed Agents。它是 Claude 平台上的托管服务，可以代你运行长程智能体。服务只暴露少数几个接口。我们希望，不管具体实现换过几代，这些接口依然适用，包括今天我们自己在运行的实现。

构建 Managed Agents，让我们遇到了计算机领域的一道老问题。怎样为“人们尚未想到的程序”[6]设计系统？几十年前，操作系统给出的办法是把硬件抽象成进程、文件这样的概念，让将来才会出现的程序也能用。这些抽象比硬件活得更久。调用 read() 时，你无须知道读的是 20 世纪 70 年代的磁盘组，还是今天的固态硬盘。上层接口一直稳定，底层实现可以自由更换。

Managed Agents 沿用了这个思路。我们把智能体的组件也做了虚拟化。会话（session）是一份只追加的日志，记下发生的一切。运行框架负责循环调用 Claude，并把 Claude 发出的工具调用转交给相应的基础设施。沙箱（sandbox）是 Claude 运行代码、编辑文件的执行环境。每个组件都可以单独更换实现。我们对接口该是什么样有明确的想法，至于接口背后运行什么，留给具体实现决定。

![运行框架连接会话、沙箱、工具与编排层。](https://wechat2rss.bestblogs.dev/img-proxy/?k=b3134831&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FWHl70lu0cr7Vt3MIm5ltL3vo4bicsq7jD8cC3ucJ267cM1icldrXuRic130s1OspbVsIqkVZCdFYSCWP3YPl4tD3icm4wgrodB0a4o9uCxhUlro%2F640%3Ffrom%3Dappmsg)

运行框架连接会话、沙箱、工具与编排层。

### 别把服务器当宠物养

最初，我们把智能体的所有组件都放进一个容器。会话、运行框架和沙箱共用一个环境。这样做有好处，编辑文件只需直接发起系统调用，也省去了设计服务边界的工夫。

可把一切绑在同一个容器里，我们就碰上了一个运维老问题。我们养了一只“宠物”[7]。按“宠物和牲畜”的比喻，宠物有名字，得悉心照料，失去它就麻烦了。牲畜则可以替换。我们的服务器就成了这样的宠物。容器一旦失效，会话随之丢失。容器失去响应，我们还得设法把它救回来。

具体说，工程师得找出会话卡住的原因。我们唯一能看到的是 WebSocket 事件流，可它无法指出故障发生在哪里。无论是运行框架有缺陷、事件流丢包，还是容器离线，看起来都一样。要查明原因，工程师得进入容器打开 shell。容器里往往还存着用户数据，这条调试途径实际上走不通。

另一个问题在于，框架默认 Claude 要处理的资源都和它待在同一容器里。客户希望 Claude 接入自己的虚拟私有云（VPC）时，只能把客户网络和我们的网络对等互连，或者把我们的框架搬到客户环境里运行。一旦要对接别的基础设施，写进框架的这个假设就成了障碍。

### 把“大脑”和“双手”分开

我们的办法是拆开三样东西。“大脑”指 Claude 和它的运行框架，“双手”指执行动作的沙箱和工具，“会话”记录发生的事件。三者各有自己的接口，对其他组件的假设很少。任何一方出了故障，都可以单独替换。

运行框架搬出容器。 拆开“大脑”和“双手”后，框架调用容器，就像调用其他工具一样，接口都是 execute(name, input) → string。这时容器就可以随时替换了。如果容器失效，框架会捕获工具调用错误，把错误传回给 Claude。如果 Claude 决定重试，就用标准流程 provision({resources}) 初始化一个新容器。我们也就不用再抢救旧容器了。

运行框架发生故障后如何恢复。 框架本身也可以替换。会话日志保存在框架之外，所以框架崩溃时，里面没有必须保住的状态。新框架可通过 wake(sessionId) 唤起，用 getSession(id) 取回事件日志，从最后一条事件继续。智能体循环运行时，框架通过 emitEvent(id, event) 写入会话，留下持久的事件记录。

![组件、接口伪代码，以及满足各接口要求的实现。](https://wechat2rss.bestblogs.dev/img-proxy/?k=1e23ee84&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FWHl70lu0cr6iajW6MhofLtJ7TLD4o04g8iaThxMgiaD6mXbPcc3P2e8qwkHqTDFdQwB1lPHpnNxju0ViaaCSn6icPGfYrgAU3o481MqhNB2T6fJI%2F640%3Ffrom%3Dappmsg)

组件、接口伪代码，以及满足各接口要求的实现。

| 组件 | 接口伪代码 | 可用实现 |
| --- | --- | --- |
| 会话 | getSession(session\_id) → (Session, Event[]) ；getEvents(session\_id) → PendingEvent[]（尚未处理的事件）；emitEvent(id, event) | 从任意事件位置起都能顺序读取、支持幂等追加的日志，如 Postgres、SQLite 或内存数组。 |
| 编排 | wake(session\_id) → void | 能用 ID 调用函数、失败后可以重试的调度器，如 cron 作业、队列消费者或 while 循环。 |
| 运行框架 | yield Effect<T> → EffectResult<T> | 能交出待执行操作，并把进度追加到会话的循环。 |
| 沙箱 | provision({resources}) ；execute(name, input) → String | 配置一次就能作为工具反复调用的执行器，例如本地进程或远程容器。 |
| 资源 | [{source\_ref, mount\_path}] | 容器可凭引用取数的持久存储，例如 Filestore、GCS、Git 远程仓库或 S3。 |
| 工具 | {name, description, input\_schema} | 能用名称和输入结构描述的能力，例如 MCP 服务或自定义工具。 |

安全边界。 在原先的设计里，Claude 生成的、不受信任的代码和凭证待在同一个容器里。一次提示注入只要诱使 Claude 读取自己的运行环境，就可能导致凭证泄露。攻击者一旦拿到令牌，就能创建新的、不受限制的会话，并向它们分派工作。缩小令牌的权限范围是一个直接的缓解办法，但它也隐含了对 Claude 拿着受限令牌能做什么的判断，而 Claude 还在变得更聪明。我们从结构上做了调整，让运行生成代码的沙箱根本接触不到这些令牌。

我们用了两种做法。可以把授权和资源绑定，也可以把凭证存进沙箱外的凭证库。对 Git，我们在初始化沙箱时，用每个仓库自己的访问令牌克隆仓库，并为本地 Git 远程连接配好授权。智能体在沙箱内就能执行推送和拉取，全程无须经手令牌。对自定义工具，我们支持 MCP，并把 OAuth 令牌存进安全的凭证库。Claude 经专用代理调用 MCP 工具。代理接收与会话绑定的令牌，从凭证库取出对应的凭证，再调用外部服务。运行框架始终看不到这些凭证。

### 会话与 Claude 的上下文窗口是两回事

长程任务常常会超出 Claude 的上下文窗口。常用办法都得对哪些内容值得留下作出不可逆的取舍。我们在先前关于上下文工程的文章[8]里讨论过这些方法。例如，上下文压缩让 Claude 保存窗口内容的摘要，记忆工具让 Claude 把上下文写进文件，供后续会话学习。这些方法还可以配合上下文裁剪，有选择地移除旧工具结果或思考块等内容所占的 token。

可一旦决定丢弃某些上下文，就可能在后面出问题。很难提前知道，未来某一轮会用到哪些 token。消息经过压缩后，框架会把原消息移出 Claude 的上下文窗口。只有事先保存过，才找得回来。此前的研究[9]尝试把上下文作为独立对象放在窗口之外。例如，把它存成一个交互式解释器（REPL）里的对象，让大语言模型编写代码，筛选或截取需要的片段。

![运行框架通过 getEvents 读取会话中的事件。](https://wechat2rss.bestblogs.dev/img-proxy/?k=c5d5929f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FWHl70lu0cr79lzvjnG2Gle2LZeTFFpy5TP1d5adeDgdWnJuB43iaKFXjWQ7YXm8RcSt1SsLSSuiazzW1K1WlV3AZoHFB4whRCKCRJ0AgKv8lM%2F640%3Ffrom%3Dappmsg)

运行框架通过 getEvents 读取会话中的事件。

Managed Agents 的会话也起到这个作用。上下文作为一个对象存在于 Claude 的上下文窗口之外。我们把它持久保存在会话日志里，独立于沙箱和 REPL。“大脑”可以通过 getEvents() 按位置选取一段事件流来查询上下文。它可以从上次读到的地方接着读，也可以从某个时刻往前倒几条，看看事情的来由，或者重读某个动作发生之前的上下文。

取回的事件在送进 Claude 的上下文窗口之前，还可以由运行框架加工。具体怎么做，由框架决定，比如调整上下文的组织方式，提高提示缓存命中率，或采用其他上下文工程方法。我们无法预测未来的模型究竟需要怎样处理上下文，所以让会话负责把上下文存好、供日后调取，让框架自行决定如何管理这些内容。接口作出的保证只有两项，会话记录能持久保存，并可供查询。

### 多个“大脑”，多双“手”

多个“大脑”。 拆开“大脑”和“双手”解决了客户很早就向我们反映的一个问题。团队希望 Claude 使用自己 VPC 中的资源。此前，托管服务这条路只能靠网络对等互连，因为运行框架所在的容器默认所有资源都在它身边。框架搬出容器后，这个前提随之消失。性能也因此受益。过去每个“大脑”都得配一个容器。容器就绪之前，推理无法开始，每次会话都得先付出全部启动成本。哪怕用不到沙箱，也要克隆仓库、启动进程，再从我们的服务器拉取待处理事件。

这段空等会体现在首个 token 的等待时间（TTFT）上，也就是从会话接下任务，到生成第一个回复 token 之间隔了多久。这也是用户最能直接感受到的延迟。

拆开后，“大脑”用到容器时才通过工具调用 execute(name, input) → string 来配置它。并不急需容器的会话就省去了这段等待。编排层一从会话日志里取到待处理事件，推理就可以开始。采用这套架构后，我们的 TTFT 中位数（P50）下降了约 60%，第 95 百分位数（P95）下降了超过 90%。要扩展到多个“大脑”，只需启动多个无状态的运行框架，按需给它们接上“双手”。

多双“手”。 我们还希望每个“大脑”都能连接多双“手”。这要求 Claude 同时考虑多个执行环境，自行判断该把任务派到哪里，比只在一个 shell 里操作更难。我们最早把“大脑”放进一个容器，就是因为当时的模型还做不到这一点。随着模型能力提高，单容器反倒成了限制。那个容器一旦失效，“大脑”正在调用的每一双“手”的状态都会丢失。

拆开之后，每一双“手”都是一件工具。调用 execute(name, input) → string，传入名称和输入，得到一个字符串。这个接口支持任意自定义工具、任意 MCP 服务，也支持我们自己的工具。运行框架无须知道沙箱是容器、手机，还是宝可梦模拟器。每双“手”都独立于具体的“大脑”，一个“大脑”还可以把它交给另一个“大脑”使用。

![多个运行框架可以按需连接多个沙箱。](https://wechat2rss.bestblogs.dev/img-proxy/?k=3778b596&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FWHl70lu0cr6UdTKq9WBctdiaECVGzGt65Ky1DVTfXQawgGOddYYic95wX5xkDTuiceJgPakLkXxpvRJIUUKH4xU2jkUloHcFIOWLiaaZyIBaC28%2F640%3Ffrom%3Dappmsg)

多个运行框架可以按需连接多个沙箱。

### 结语

我们面对的依然是那道老问题，怎样为“人们尚未想到的程序”设计系统？操作系统之所以能沿用几十年，是因为它把硬件抽象成足够通用的接口，让当时还不存在的程序也能使用。我们设计 Managed Agents，也是希望它能容纳未来围绕 Claude 开发的运行框架、沙箱和其他组件。

从这个意义上说，Managed Agents 是一个“元框架”。Claude 将来究竟要用哪种运行框架，我们把这个问题留给未来。系统提供通用接口，让多种框架都能接进来。比如，Claude Code 就是一套出色的运行框架，我们用它处理许多不同的任务。我们也展示过，为特定任务设计的框架在细分领域能做得很好。Managed Agents 可以容纳这些做法，随着 Claude 能力的变化持续适配。

设计元框架，需要对 Claude 周围的接口作出明确取舍。我们预计 Claude 需要操作状态（会话），也需要执行计算（沙箱）。我们还预计，它需要扩展到多个“大脑”和多双“手”。这些接口的设计要让它们在很长的任务周期里依然安全、可靠地运行。设计时，我们不预设 Claude 需要多少个“大脑”、多少双“手”，也不预设它们各自运行在哪里。

### 作者与致谢

本文由 Lance Martin、Gabe Cemaj 和 Michael Cohen 撰写。感谢 N.T.A. 和 Jeremy Fox 就这些问题与我们交流。特别感谢 Agents API 团队及 Jake Eaton 的贡献。

英文原文 · Anthropic[10]

### 参考链接

[1] 使用文档　<https://platform.claude.com/docs/en/managed-agents/overview>

[2] 构建有效的智能体　<https://www.anthropic.com/engineering/building-effective-agents>

[3] 长时间运行的任务　<https://www.anthropic.com/engineering/harness-design-long-running-apps>

[4] 设计运行框架　<https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents>

[5] 过时　<http://www.incompleteideas.net/IncIdeas/BitterLesson.html>

[6] “人们尚未想到的程序”　<http://www.catb.org/esr/writings/taoup/html/ch03s01.html>

[7] “宠物”　<https://cloudscaling.com/blog/cloud-computing/the-history-of-pets-vs-cattle/>

[8] 先前关于上下文工程的文章　<https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents>

[9] 此前的研究　<https://arxiv.org/pdf/2512.24601>

[10] 英文原文 · Anthropic　<https://www.anthropic.com/research/managed-agents>

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=ea8bf4ed&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU2NzkxNDY0Ng%3D%3D%26mid%3D2247491339%26idx%3D1%26sn%3D290838c20ccbb508e122edd03fa95156)
