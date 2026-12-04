---
title: "28年老巨头出手！再也不怕Agent写Bug啦～"
source: "袋鼠帝AI客栈"
category: "人工智能"
score: 66
published: "2026-12-03T20:36:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkwMzE4NjU5NA==&mid=2247523243&idx=1&sn=ac4634275c1c18204c16c36c1aaea644"
tags: ["AI Coding", "代码安全", "Agent运维"]
---

# 28年老巨头出手！再也不怕Agent写Bug啦～

作者以PocketOS删库、Cursor与Claude Code漏洞为例，讨论AI编码Agent带来的代码安全与测试问题。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkwMzE4NjU5NA==&mid=2247523243&idx=1&sn=ac4634275c1c18204c16c36c1aaea644)

## 内容

原创 袋鼠帝 2026-12-03 20:36 云南

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=08fd6ddc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FPF8icWqEe2PTQRrt0bRDic4YnkJf4AYMxIkrXU0NeVM47QbcxcoKZQXrr0n593PPADh8LMMWHqV6SssLRiaLPUianyEK6j2ggLo84CSLFFwsUib8%2F0%3Fwx_fmt%3Djpeg)

都2026年了，还在靠提示词祈祷AI Coding无Bug吗？（附解决方案）

AI 9秒删光公司生产库，还写了封检讨书：2026年，提示词已经管不住Agent了。。

大家好，我是袋鼠帝。

前两天跟前公司的老同事闲聊AI，我问他，现在公司是不是测试和写代码都是 AI 来了，外包人员还剩多少？

他回了我两句话：

AI确实一定程度上替代了人工，之前公司的外包都少了很多了。

但其实又迎来了新的问题，就是AI写的代码，还是有很多问题。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=2157d220&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PTMzCM0wsXGlAcJVQ0HWj2LRIodTx2DFPiaLSul3ibzAIstXUoTasiaMJgrictGBzdvXxY5JuCvvicaFlIiblurOXaYtaX5Cv7d30U94%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

其实到了 2026 年，AI 写代码早就不只是极客圈的自嗨，公司是真的把它用进业务，并砍掉很多成本了。

但后面那句，恰恰点破了 AI Coding 最头疼的事。

前两年大模型只会陪聊，有时候胡说八道最多浪费点时间。

但随着Agent的发展，像Claude Code、Cursor、OpenClaw、Codex、WorkBuddy 等这些 Agent，全都长了手脚，能自己读代码库、调接口、写脚本，甚至直接操纵端敲。当给了很多权限后，它一旦失手，闯祸的速度可比人快多了。

比如今年 4 月底刷屏海外的 PocketOS 删库惨案。

PocketOS 用 Cursor + Claude Opus 4.6 排错，系统提示词里明明写死了禁止破坏性操作，AI 还是在 9 秒内清空了生产库和同卷备份，事后写了封书面检讨。。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=f0a19f85&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PQzib8gtic4qLawT9oGohl3qYyj4OSwJIDLnmzh29RM1YTDs6vwPn2hWl2RUoNXJcvusnia1fThypibumTprLqewHpiaLsvq5lHhU5w%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

AI 偶尔自己抽风就够难的了，如果外部还有人使坏就更难防住了🤦‍♂️。比如AI写的代码有漏洞：

今年 Cursor 还爆出 9.8 分高危漏洞（CVE-2026-22708），间接提示词注入就能绕过白名单静默执行命令，Claude Code 也被披露漏洞（CVE-2026-21852），打开恶意仓库还没点信任，API Key 就被悄悄传走了。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=1ee4224e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PShR8nuewvg7dicpkakLweu5TEDXoFxHyqjJQhe3iauRq0sibwy0icF7edgrbPWiaeHepPTJib3bZ3vuYarNHrvia6RAhbcZE4deVjK80%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=47c0fb2c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PTgZ7C1WkeX6nLV0Dooc627UAd5icTrRolYtXugFHWCR4NydTjicLoJuiabTzJribA7hawnyHQ839o9DzFqrBZkOYht1IUQoq4EEEI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

提示词顶多算贴在墙上的禁止吸烟标语，全靠 AI 自觉。真碰上异常或者提示词注入，标语根本拦不住。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=c757dfb5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PSicyCYibbiaQgPQRFcSv3yvJzSGjwibyAysEt3GgicjliaJAqQmaB3B8icmzpibibpsSlwPRk3nU8AUJvqcSmhGUDFbHBXWJiaWia0zTItls%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=240e384f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PQol4eTzDqqqMzyziaw7GvMsag3Ohvy6p2zOLp5vR1j9LkS0iaZM3aia76mf0xOuLhLuwiaDgkAKxqEYsZLKibpbSXcBCnxXmZAAX0E%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

所以 2026 年大家开始扎堆给 AI 造执行沙箱（Agent Sandbox），类似于进门直接没收打火机🤣。

海外的 E2B、Daytona，国内的云厂商也都下场了。

不过绝大多数方案走的都是轻量虚拟机（MicroVM）或容器路线，相当于给 Agent 配一台云上迷你 Linux 电脑。重型任务没问题，但业务里其实有大量低频、间歇性、事件驱动的轻量任务，比如用户点一下，Agent 动态写段小逻辑跑个几十秒，然后半天没人调。为这种短步骤任务去拉虚拟机或者养一堆容器池，总感觉有点重，冷启动、闲置账单，加上出海业务跨大洲回传的延迟，这些都是成本。

不过前两天，我偶然看到了 Akamai 的另一种方案，Akamai Functions 加上 Akamai Agent Sandbox。

它压根没跟风卷迷你电脑，直接拿 WebAssembly 和开源项目 Spin，在自家全球边缘网络上搞了一套函数级双层隔离，还挺有意思的。

**做 CDN 的老大哥，怎么开始给 AI 做沙箱了？**

先简单给大家介绍一下 Akamai：

当年背过程序员面试八股文的兄弟，大概率知道一致性哈希（Consistent Hashing）这个算法。

背得滚瓜烂熟，你可能不知道它的祖师爷其实就是 Akamai。

时间倒回 1998 年，那会儿互联网刚起步，网页动不动就卡死。万维网之父 Tim Berners-Lee 当时在 MIT，担心后面激增的全球访问把互联网挤爆，就跑去找 MIT 应用数学教授 Tom Leighton 求解。Tom Leighton 带着研究生 Danny Lewin，硬是用数学搞出了分布式路由和一致性哈希算法，同年创立了 Akamai（夏威夷语里聪明的意思），并发明了全世界第一张商业 CDN。

后来二十多年，Akamai 一直稳坐全球边缘网络和安全大厂的头把交椅。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=d40bdb84&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PQv9YuHpkZjRx1ic7KDZx3gH75GQPichW3UDBSZZmtK3qI0KX9Wl9hzjSeicomvxsIuL8mOUKhnL0U0cHDFGhQzyYW6SfxIsCwMRg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

它在全球有4000 多个边缘节点，覆盖 130 多个国家、600 多座城市，接入 1200 多个网络，平台容量 1000 Tbps。

近几年 AI 浪潮一来，这位老大哥转型的相当快。

2022 年，它买下了开发者圈子口碑很好的独立云厂商 Linode，补齐计算和云原生底座，整合成了现在的 Akamai Cloud。到了 2025 年，它年初先牵手了 WebAssembly 无服务器领域的先锋公司 Fermyon（也就是 CNCF 开源项目 Spin 的缔造者），12 月 1 日便直接宣布完成收购。

全球边缘网络、云底座，再叠加上 Fermyon 的 WebAssembly 运行时，Akamai Functions 和 Agent Sandbox 就这么诞生了。

**不给 AI  配电脑，到底是怎么把AI关起来的？**

这还得先从WebAssembly说起。它这几年其实有点尴尬，2017年各大浏览器就都支持了，当时大家想象的是在浏览器里跑游戏引擎、跑Figma，后来也有人想把它搬到服务端，但感觉一直没真正火起来。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=a7bf1b67&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PSRx4cZep6WDs0XSQuVqn16r2Ria7VcAuJfjfic6HucnYy7DibdE669nZdpCwhDtE5WynbS8cQC3DHvDncKhYPAzB4OHywItnDBDA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

11月，Akamai的产品副总裁Matt Butcher（也是Fermyon的联合创始人）写了篇博客，大意是：WebAssembly没有错过风口，只是AI来晚了。

他说，WebAssembly当初要解决的问题，正好就是Agent现在遇到的问题。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=76d7ed2b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PQq4tnicNqIiaNA9hcZ5WEhvnUa6zV4pgr8AUSfqWEImyvPIm4e5hprnkmTtyow3s3n9NB8zNhMz4icXxBdPLYySceIoA6CRDzJXk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

我想了一下，还真是。

WebAssembly设计的初衷，就是安全地跑一段你不信任的代码，还要启动快、到哪都能跑。而Agent现在一直在生成这种代码：一次性的数据清洗脚本、临时生成的API调用等等...

所以，它是怎么把AI关起来的呢？

**一、底子：WebAssembly + Akamai Functions**

WebAssembly可以理解为一种通用格式，Rust、Go、JavaScript、Python、C++这些语言都能编译成它。

它最大的特点是，默认什么都没有：不能读文件，不能上网，不能读环境变量。

宿主给一项，它才能用一项。

有点像外包同事入职第一天：工位有了，电脑也开机了，但所有系统账号都得单独申请，批准哪个才开哪个。

再加上它启动低于毫秒级，包体又很小（几KB到几MB），就可以奢侈起来：Agent每次想跑一段代码，就给它开一个全新的沙箱，跑完就丢了。

Akamai Functions就是把这套东西铺到了它的全球网络上：一次部署，全球运行，不用选区域、配副本；按调用次数计费，函数不跑不花钱；还能直接插进CDN的请求流程里，轻的逻辑在边缘处理，重的活路由到云端的CPU、GPU。

*PS：Akamai本来还有个EdgeWorkers，适合改个HTTP Header这种毫秒级小逻辑；Functions更适合多语言、稍复杂一点的工具处理。*

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=684c590a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PTyN9W6CdJj5FibIbUPEZib5qia8ibqGictmqCxV5V7gaGGvicxEbX40oCibzBVjsSrTxniaKHbBBnlOwSvZZGPbOS6kbUsTb83ibBBcEag%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**二、双层隔离：函数里套着函数**

这是Agent Sandbox最核心的设计。

外层：Agent本体是一个Spin应用，跑在Akamai Functions的环境里，它的任务步骤、工具调用都在这一层。

内层：Agent生成的代码，不在Agent自己的环境里跑，而是被扔进里面再套一层受限的JavaScript或Python运行时。叫Function inside a function。

还是拿外包打比方：外包同事本人在公司指定的测试环境里干活，写出来的脚本，得拿到另一台单独的机器上跑。

这样一来，就算生成的代码写错了，或者被提示词注入带歪了，都被隔离在了内层，用不上Agent那一层的全部能力。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=6efda766&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PSRJXVm5eenzAZmcsgTwD9jcZJA8lFgUhz1XISLjs2FVlaU5nXhxNNxz4ibeKzia4LSc54LtbnxWntQMROfvzPIzRh3bHU0quiamY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**三、默认"拔网线"，加 URL 白名单和资源硬上限**

前面 Claude Code 窃密，核心就是执行环境能随便往外发请求。

而WebAssembly 天生显式授权，宿主不给的能力根本碰不到。然后Agent Sandbox 直接默认禁止内层生成代码发起任何出站连接，只有运营者写进 URL Allow-list 白名单的地址才放行，同时锁死 CPU 和内存上限，裁切高风险系统 API。

举个例子：一段数据清洗脚本被注入了一行代码，想把数据悄悄发到一个陌生域名。在这里，这个连接会直接被拒掉，因为那个域名不在白名单里。

而且它压根不赌代码看起来安不安全，默认代码随时可能出问题，把允许访问的地址做成可审阅的架构配置。提示词指导把事办成，Sandbox 管安全边界，分工明确～

**四、还有几个值得一提的细节和局限性**

Agent Sandbox跑在全球的Akamai Cloud核心区域，部署一次，请求自动路由到最近的可用实例。

每一步的上下文存在KV Store里，Dynamic Functions还能把Agent生成的小工具、动态页面直接发布成函数。

模型这块是开放的，任意OpenAI兼容的模型都能接入。

不过它现在还是技术预览，要去官网申请。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=ec5ffc48&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PTDwd4bbovialTibH9PBXhE9jXtx9rGhfNajfSpb3fhnmibqmnuP6PamPian8iauqBd2Uj7WwCtf5RyR1rpvBMiaz3vrYd50T9tl4xOc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=69b8d28e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PQlKCqNc8icWUicDRajjmQVJUhxicP9dWewlsIq3pz7t0pDfUNGH0MeokjRlWibbHDibvpbkjA8ZuSu65jKMoINxXebgLTiahflYxeU4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

每一步大约跑一分钟，然后暂停，等下一条指令。所以它更适合那种间歇性、一步一步干活的Agent，不适合连续跑几个小时的任务。支持长时间运行的Stateful Components还在路线图上，现在还没有。

它不能装任意的包和二进制，没有GPU，也不是完整的Linux或者虚拟机。想让Agent在里面装一堆原生依赖、调个ffmpeg，目前还不行，这种需求还得找容器、microVM那类方案。

还有，它不是模型，不是Agent框架，也不是提示词过滤器。它管的是代码能访问到什么。如果你自己把生产库的地址也加进了白名单，那它也救不了你🤣

**「最后」**

我又想起开头前同事发来的那两句话。外包少了很多了，不过 AI 写的代码问题也很多啊。

以前在证券公司做后端研发和项目经理那会儿，整个团队最怕的其实是半夜手机突然响起，线上出故障。

业务需求开发慢两天顶多挨顿骂，生产出事那是要"命"的。

过去两年 AI 发展得太快，大家每天都在惊叹模型的进步，甚至小白也能快速手搓一个应用。但能把代码写出来，和敢把代码放进生产环境跑起来，完全是两码事。

2026 年，从 PocketOS 那场 9 秒删库，到 Cursor 和 Claude Code 接连爆出的高危漏洞，行业其实已经在拿真金白银交学费了。

决定 AI 能不能真正接管企业核心业务的，往往得看出事的时候，底层系统能不能把最坏的结果兜住。

单靠提示词祈祷 AI 别闯祸肯定是行不通的，到时候AI反手给你写个道歉信，打骂它都没有用，总不能把它开除吧，你更不能要求它赔偿...

把安全边界焊在运行时沙箱里的 Agent 工程化，才刚刚开始。

大家各自公司里面，现在的AI写代码率有多少？你们是怎么解决安全问题的，欢迎评论区一起交流～

我是袋鼠帝，一个致力于帮你把AI变成生产力的博主。我们下期见～

能看到这里的都是凤毛麟角的存在！

如果觉得不错，随手点个赞、在看、转发三连吧~

如果想第一时间收到推送，也可以给我个星标⭐

谢谢你耐心看完我的文章～

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=16b9fc7a&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkwMzE4NjU5NA%3D%3D%26mid%3D2247523243%26idx%3D1%26sn%3Dac4634275c1c18204c16c36c1aaea644)
