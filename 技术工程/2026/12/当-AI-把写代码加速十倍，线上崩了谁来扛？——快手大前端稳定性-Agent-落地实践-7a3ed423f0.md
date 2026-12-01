---
title: "当 AI 把写代码加速十倍，线上崩了谁来扛？——快手大前端稳定性 Agent 落地实践"
source: "快手技术"
category: "技术工程"
score: 75
published: "2026-12-01T18:06:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg2NzU4MDM0MQ==&mid=2247501793&idx=1&sn=ddf114beb8321f04f511e942715750ba"
tags: ["柯南Agent", "快手稳定性", "采纳率80%"]
---

# 当 AI 把写代码加速十倍，线上崩了谁来扛？——快手大前端稳定性 Agent 落地实践

快手大前端团队介绍稳定性Agent「柯南」，通过架构、评测与Skill工程将故障排查采纳率从30%提升至80%以上。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg2NzU4MDM0MQ==&mid=2247501793&idx=1&sn=ddf114beb8321f04f511e942715750ba)

## 内容

原创 快手技术 2026-12-01 18:06 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4cd31f39&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F1gVUsotpT1XFftFABQdQ8CAoqtE3tglOQFwjKm69PvIbJy8HgCW3e0TJxCZibJSqQB0VBuZZfGb0jpz3fQiafiaQ32REzOyjd7VGX1oYKibphDc%2F0%3Fwx_fmt%3Djpeg)

会自己排查线上故障的 Agent！

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=4133fd75&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FkTR2HQBMfv2z7RLABU4sI66ckQLJVCVpWVF4VKQ1wpuB9K5UQ6vuYgB9JScIGibdBJloTp6cM8pZCUabZ6TiaGbg%2F640%3Fwx_fmt%3Dpng%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%26tp%3Dwebp%23imgIndex%3D0)

**导读**

当 AI 把代码生产推向 10 倍速，下游的排障止损兜底能否守住线上防线？过去一年，我们构建了大前端稳定性 Agent「柯南」——纵使异常千奇百怪，真相只有一个，做所有 Bug 的归宿。本文讲述建设「柯南」将采纳率从 30% 死磕至 80%+ 的全过程，拆解架构、评测、专家经验转化与稳定性基建 Agentic 化的实战取舍。

**目录![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=71fd8e92&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_svg%2FZqDaDiccbgkjkXh51mrAMoT3ZCACkYnlug8cUETdh9Day9fNPrUxPnf16aImK9XpkTCvMufrR9HiaPqbFKCRMxoMlZmAlwZCog%2F640%3Fwx_fmt%3Dsvg%26wxfrom%3D13%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D1)**

一、背景

    1.1 当 AI Coding 踩下油门

    1.2 大前端稳定性长期痛点

    1.3 AI + 稳定性的可行性分析

二、产品能力 & 实际成果

    2.1 产品形态设计

    2.2 核心业务成果

三、技术方案 & 实施过程

    3.1 架构选型：Build for the future model

    3.2 评测度量体系：如何实现越用越准

    3.3 Skill 工程：Polanyi's paradox

    3.4 上下文与多仓源码底座：巧妇难为无米之炊

    3.5 端侧硬核基建：iOS KOOM & Android Omni Trace

    3.6 Agent 生产部署与观测：稳定运行和可观测

四、总结 & 展望

    4.1 开发总结感悟：the beginning of infinity

    4.2 未来展望：突破静态上下文极限，走向动态环境验证

五、 团队介绍

**一、背景![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=71fd8e92&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_svg%2FZqDaDiccbgkjkXh51mrAMoT3ZCACkYnlug8cUETdh9Day9fNPrUxPnf16aImK9XpkTCvMufrR9HiaPqbFKCRMxoMlZmAlwZCog%2F640%3Fwx_fmt%3Dsvg%26wxfrom%3D13%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D1)**

1.1 当 AI Coding 踩下油门

Claude Code 创造者 Boris Cherny 曾抛出一个追问：“当写代码被解决之后，接下来会发生什么？”过去两年，AI Coding 重塑了研发日常，但从更大范围视角来看，生产提速的背面却是三个正在叠加放大的稳定性风险源：

* 代码变更规模迅猛膨胀：需求到代码的转化门槛大幅降低，多端高频迭代下代码规模与日常提交变更增速迅猛，上游风险输入源持续扩大。
* AI 生码局部最优隐患：AI 生码天然倾向沿着「最小阻力路径」让眼前的报错消失——在几百行局部上下文里补个判空、吞掉异常或包一层异步回调，代码立刻能跑通；但在快手这样用户量级的生产级环境，线上稳定性故障极少来自单点语法错误，绝大多数源于跨模块隐式耦合、多线程竞态与生命周期错位。
* 研发对代码掌控力退化：当大量代码由 AI 生成、研发只做浅层浏览时，团队对系统的底层掌控力也在退化，一旦突发故障，可能将无人答得出“当初为什么要这么写”。

在快手这样的巨型 App 里，发版必解月均分配仍达数百例，应急报警处置事件月均几十场，前置左移无法完全消灭线上问题。复杂软件稳定性本质上是不完备性证明问题——测试只能证伪，不能证真（Edsger W. Dijkstra 《Notes on Structured Programming》（EWD249））。当上游代码生产吞吐被放大了一个量级，而下游线上告警、根因定位、止损决策与修复回归的处置吞吐几乎还是零加速——填平这道生产与处置的吞吐缺口，是大前端 AI Native 研发范式绕不过去的“最后一公里”。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=09944849&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F1gVUsotpT1V0ViajEOXFkqqAPVcduCrxHfjP7ur1s3wazHlzmd82PFLWXiaEYqTxQWdPRZibApklaxNxdajsxuiaoQofKZWdYxdRCfpZREANzeE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图 1：上游生码提速与下游处置吞吐失衡，在大前端单进程状态空间中被显著放大

1.2 大前端稳定性长期痛点

上述三类增量风险一旦进入大前端线上环境，排查难度会被进一步放大——大前端几乎所有复杂度都挤在用户设备里那一个受限的 App 进程内，长期面临三重固有痛点：

* 终端环境高度异构：仅 Android 一端线上就同时跑着 100+ 定制 ROM、20000+ 款机型，叠加每日上万次实验开关下发与复杂手势及各种时序问题叠加，大量偶现崩溃线下根本无法简单复现。
* 端侧采集天然两难：CPU、内存与带宽极度受限，采多了线上卡顿，采少了只剩残缺栈帧。内部问卷显示 96% 的研发反映日常排障存在明显痛点（69% 苦于偶现现场信息过少，50% 淹没在无关日志里）；行业调研显示其实工程师 35%～50% 的时间都消耗在调试与验证上（ACM Queue《The Debugging Mindset》）。
* 跨运行时边界盲区：原生代码、KMP、React Native、自研跨端动态化框架与 Web H5 在同一进程混跑，虚拟机、JS 引擎与 C++ 层共享地址空间，问题常横跨应用层与系统底层。

以一个过去长期线上头部的 Android NPE 问题为例，崩溃栈从顶到底全是 ViewGroup.dispatchGetDisplayList等纯系统渲染帧，异步改坏 UI 状态的第一现场早已消失，即使是丢给当下能力 SOTA 级别的大模型，也只能得到“建议检查多线程操作 UI”的套话。最终疑难问题全积压给团队内的专家，新人只能提申请去必解或者延迟发版。

1.3 AI + 稳定性的可行性分析

AI 究竟能不能解开大前端稳定性的困局？从能力结构粗看比较契合：排障是强推理活动，本质是一场从残缺物证出发做演绎、归纳与溯因推理的科学实验（参考 MIT 6.031（Debugging）），这点特征和 LLM 的长链推理能力相契合，某种程度 AI 是超越人脑的——人脑工作记忆同时只能追踪约 4 个变量，而大模型可以并行扫描上百个上报维度、几十个线程栈与海量日志。

但仔细看把大模型真正放进线上排障场景，会发现它与 AI Coding 最本质差异和难点：线上排障缺少即时的形式化验证信号，且重度依赖私域系统里的各种现场证据，这些都是柯南建设的核心能力壁垒。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=23f1de2f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F1gVUsotpT1VuzQ0elKOXB4R3XExgwAKC46u6CUicer2TaKGoCUibQCE9MQlJjRSDBblr45hRkvFNXxA0CZAWJNFklmbic231ZavHSvTvZia49qE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**二、产品能力&实际成果![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=71fd8e92&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_svg%2FZqDaDiccbgkjkXh51mrAMoT3ZCACkYnlug8cUETdh9Day9fNPrUxPnf16aImK9XpkTCvMufrR9HiaPqbFKCRMxoMlZmAlwZCog%2F640%3Fwx_fmt%3Dsvg%26wxfrom%3D13%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D1)**

2.1产品形态设计

围绕大前端稳定性保障全链路，柯南提供覆盖「发版必解」「线上报警处置」「日常/活动巡检保障」三类高频场景，直接嵌入研发日常高频使用的三类工作入口：

* IM 群聊与私聊机器人：报警触发后自动建群拉齐相关值班人，按处置进展在关键节点静默推送结构化卡片——将核心结论与待确认操作置顶、完整证据链收进折叠区，避免推理过程刷屏干扰高压决策，确保 3 秒内抓住重点；日常也可私聊发送异常链接随时发起诊断。
* 监控平台侧边栏 Web 助手：研发在监控看板查看 Crash、ANR、JS 异常或白屏详情时，点开右侧边栏即可就地唤醒柯南，当前页面的平台、版本、时间窗与堆栈筛选条件自动注入免填单，支持多轮追问证据与确认生成修复 MR。
* 柯南 CLI 本地命令行工具：一方面打通远端监控现场与研发本地工作区，顺应研发在终端使用 AI Coding CLI 的操作惯性，并原生支持无头（Headless）模式，便于 CI/CD 流水线、定时巡检脚本与自动化验证系统直接编排调用。

三类场景应用示例：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=dc84ab46&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F1gVUsotpT1XNZAFS5bHzTQPhMEXoYYRLaseEfrU75jEcHoO2pNpYA5UGqHvpNP6CTnCgmK5lcvVL0VUic2Ol9TxMltByWxktCPgicD9x54z04%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图 2：柯南三端产品形态定位与代表性实战处置闭环

2.2 核心业务成果

经过 1 年的密集打磨，柯南已从最初 1 个人的原型探索，演进为快手大前端日常依赖的排障基础设施：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=dbd2bc1c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F1gVUsotpT1WdiaVQuC8TR4QvxwnYrQyB5DfpmLMmm2Y4Pic7sTSa3lCkszuZhuicb23IhyL2CQDD5hIe8x9Nnq2Iia1HKVdnJKGpfBKWREFCVr8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

注：L3 表示根因结论被直接采纳，分级标准与统计口径见 3.2 节。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4e777b73&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F1gVUsotpT1Xs2f45y3NXwC25ZhZZQ4yVC2c6zh6gtLZVA409NjPuwxwZ6dcrEItvibibd0sjOnF8OvjbXJYFQshbeLLeZY3Lf42hMpcxfYjNU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=009b5d74&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F1gVUsotpT1XhqJwDdBMjPXMknvWWGasRSZPUdIsr8M7wYybicicTicibT1moNJDAbc4JK9ZfvPiaN2gMLjqVIiahYUagvDj5UqutJwBcIzMljDF3M%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图 3：大前端三类稳定性问题的单题边际排查成本曲线

从问题排查难度与单题边际人力成本来看，线上稳定性问题大致呈 7 : 2 : 1 分布，目前柯南在这三类问题上均取得了较好的实战效果，举例来说，苹果 iOS 27 beta 测试期，某组件拷贝 class\_rw\_t 时突发 EXC\_BAD\_ACCESS，当时对应版本的苹果 objc4 源码尚未开源；柯南自动拉取崩溃机型的 libobjc.A.dylib 二进制产物反汇编比对，几分钟内确认普通类 class\_rw\_t 结构体已被新系统从 32 字节压缩为 16 字节，并给出了标志位兼容方案——要知道在过去，这类缺少系统源码的底层兼容疑难，起码需要资深专家投入好几天时间逆向研究才能定位。

**三、技术方案&实施过程![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=71fd8e92&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_svg%2FZqDaDiccbgkjkXh51mrAMoT3ZCACkYnlug8cUETdh9Day9fNPrUxPnf16aImK9XpkTCvMufrR9HiaPqbFKCRMxoMlZmAlwZCog%2F640%3Fwx_fmt%3Dsvg%26wxfrom%3D13%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D1)**

3.1 架构选型：Build for the future model

 早期重型编排本质上是对当时模型规划能力不足的“拐杖补偿”；当模型具备可靠的多步纠偏能力后，顺应 Rich Sutton《The Bitter Lesson》的启示主动给外部脚手架做减法，反而能释放分析上限。 

2026 年 3 月，我们确立了Build for the future model 的选型原则，整体切换至 Claude Agent SDK 底座——不在模型能力快速演进的通用推理层重复造轮子，而是顺应模型进化方向聚焦于「轻 Agent（薄 Harness）、重上下文基建」。正如其核心设计原则所强调的“给 Agent 一台计算机（Giving Claude a computer）”，会话管理与上下文压缩开箱即得；配合预置 16 个三端符号化与逆向工具的 Agent Runtime 沙箱，团队得以聚焦打磨领域 Skill 与私域上下文。在此基础上，我们按任务确定性划清了三级分工：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=67389731&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F1gVUsotpT1VlgStC4eNHn9AwyrJz43Ciaf0xfqqzvptLicrJRw7rcq3LGLVJicAEic0EajUAOIfcFJ6Bu94Mav42eNSFqvFnASv8dmVdey2fLLU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这样切分的目的很明确：流程固定的交由代码保证确定性与响应速度，材料齐全的交由单次推理控制开销，只有必须看上一条证据才能决定下一步的疑难排障才交给多轮 Agent。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=82af39bd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F1gVUsotpT1W3A0Cyibd0s8GJbbBI4vFb5MNbAxPZZBYL3r0RibTYiazjO5SNJnbPhacPBKxVXXqWMBgcGFrECzhO3uM0YRfucn5HAOMVxL6icqA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)图 4：柯南 AI 五层工程架构与纵向迭代飞轮

3.2 评测度量体系：如何实现越用越准

架构底座搭好是起点——柯南能把采纳率从最初的 30% 硬生生磨到 80%+，靠的是专家团队一条条 Case Review 死磕出来的硬功夫，评测度量体系，是驱动这一切达到“越用越准”的背后原动力。

1）L0 ~ L3 采纳率标准

建立科学的度量体系 L0 ~ L3 采纳率：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=53a6ddc4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F1gVUsotpT1Vm8suqVe6dSLNUzKVoXquP5h3rz31vEiaC8INhfDTPiapQtoO3VfzYic9kSpt4iayInibYsOEmStwjUZntPqDnleWmomc6xTGaspOk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

指标牵引上，项目早期底座尚在磨合，团队先锚定提升 L2 采纳率，然后再切换为严卡 L3 直接采纳占比。日常复盘中，未达 L3 的会话全部进入败因拆解，已达 L3 的会话也会审视是否存在工具绕路与耗时压缩空间。

2）从专家 Case Review 到 Review Agent 协同审计

早期每周固定召开专家 Case Review，由各端专家人工逐条回放推理轨迹、定位失败落点——这一阶段的人工深审必不可少，正是通过累计 40+ 场 Case Review、精审 1000+ 真实案例，团队将问题精准分流回 Skill 层、监控数据层或端侧采集层，累计合入 300+ 个改进 MR。

随着周会话量快速增长，纯靠人工通读几十轮工具轨迹难以为继，我们在中期引入了物理隔离的独立 Review Agent 配合 AI 预标注，将周标注人力从 3 人日压降至 0.5 人日：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e0078a30&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F1gVUsotpT1UlicUhCDLBfwSX3nVdViavkmZZYk2nEgWz13BNibw4z6rMsYA8twzaWKdm8z2RhhbRXrohW96ZT6HictsyukA2AJt5ib4ENdqtLQEo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图 5：Case 标注归因平台与独立 Review Agent 双维审计报告示意

3）持续演进：受控的 Skill 爬山自优化验证

在跑通“人工 Case Review + Review Agent”之后，审计发现问题后仍需人工改写 Skill、重跑会话、逐项比对。近期我们正探索把这段重复验证劳动自动化串起来——维护一个专门负责迭代验证的自优化 Skill（借鉴 Skill-Creator 爬山优化思路），不过项目组仍然坚持不做无人值守的“自动改规则自进化”。

3.3 Skill 工程：Polanyi's paradox

柯南目前已接入 80 多个 Skill。在生产实践中，Skill 工程真正要解决两个核心问题：一是专家经验转化——排障经验受制于“波兰尼悖论”（专家的隐性直觉高度内化，可能“不知道自己知道什么”，靠突击写静态文档必然遗漏关键判据，只能从真实案例复盘中提炼）；二是大型 Skill 工程治理——当规模增长到数十上百个跨端 Skill 时，如何防止跨端规则污染与失控膨胀。围绕这两点，我们从底层组织到上层交付做了四层协同设计：以仓库隔离做规模治理底座，用单 Skill 最佳范式与三层私域知识并列解决“怎么查”和“懂背景”，最后用诊治分离守住输出边界。

1）目录隔离与规模治理

* 独立仓库与秒级发布回滚：将全部 Skill 从主服务拆入独立 Git 仓库，脱离主工程发版周期，直接支持独立发布、灰度验证与秒级回滚。
* 按“平台 + 异常类型”物理隔离：细分为 android-java-crash、ios-watchdog、web-js-error 等独立目录，杜绝跨端上下文污染与改一处伤全局。
* 准入门禁与防膨胀治理：配置专属 CI 自动校验元数据与重名冲突；同时参考 OpenAI《Harness engineering》 保持入口精简，合入前评估相邻场景误伤并定期合并同源规则，严防“坏一次补一条死规则”。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1032afcd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F1gVUsotpT1UiclhRHj2sGGzWkFYicE1ibxNibgCNx2TiaiayaGyiaLPsawI2sNpvEu7e63QA1f5ibjESHSPibhsFvK2TGY4AteUtVuFIKibys4IVV0FMQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)图 6：柯南大型 Skill 仓库分层架构与单包三级按需加载机制

2）最佳范式：原子脚本 + 结束点自检

早期把排障写成固定死板的线性步骤（“第一步调 A、第二步看 B”）往往适得其反：规定越死，Agent 越笨，剥夺了模型遇到意外线索动态拐弯的长处。我们在实战中沉淀出「原子脚本 + 结束点自检」的排障 Skill 最佳范式：中间过程把取数、解混淆、反汇编收进 scripts/ 独立脚本，只输出客观结构化数据并交由模型自主组合；出口则用 Q1～Q4 四问自检卡住证据闭环：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4e070683&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F1gVUsotpT1UnVQPBd5ia0iaPiaRr1hvLB6yYpXxRwibGOS9ZYgyUg9ZqicdPJlLcQo4Ez30jMe1t1Y8oGk6GvURKUl4icOOkN2XvmmjGiaOuk5voD4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图 7：Crash 排障 Q1~Q4 结束点自检引导与置信度分层

当查证耗尽仍缺 Q4 正向证据时，系统按预置兜底模板显式标注「推测」并列出缺失证据项（如“深层原因待进一步验证，目前缺少：……”），严禁强行编造确定性根因；公域模型未知的私域机制则浓缩进 references/ 按信号触发（如 Android NoClassDefFoundError 优先核查插件安装状态，Web 区分大盘激增与单点 SourceMap 反解），省去无效绕路。

3）私域知识分层与 Memory 闭环

跨会话内部私域知识摒弃“全量文档切片塞向量库”的粗放 RAG，按更新频率分三层供给：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b258b693&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F1gVUsotpT1XODvUKv3nQviciavOK8uDicHH0rWRsqQAhticT3bic5E9SQdg2hBovSX1YbFwj7tibkFhicExb1v47qh2E08jTjUOl8JaoibGWaomLIS0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

System Prompt 装配原则：稳定背景前置，动态会话信息后置（TypeScript · prompts.ts）

```
export function assembleSystemPrompt(ctx: RuntimePromptContext): string {  
  return [  
    ...STATIC_PROMPT_LAYERS,  // 稳定背景前置：角色边界、发版/灰度节奏、平台术语与输出规范（跨会话不变，复用前缀缓存）  
    renderRuntimeContext(ctx) // 动态会话信息后置：会话 ID、群成员角色等运行时字段垫底，避免破坏前序缓存前缀  
  ].join('\n\n');  
}
```

历史案例严卡“可识别、有实锤证据、可复用”准入线，人工审校后按 1800 字内整篇入库；报警快速分析阶段检索一次并透传给后续深度分析复用，同时确立边界：历史案例只产排查假设，结论须由当次实时样本独立实锤。

4）诊治分离

把“查根因”和“写补丁”混在一起，模型极易为凑出一个省事的判空补丁反推简化根因。因此我们严格实行诊治分离：排障期禁出修复代码；仅当 L2/L3 根因实锤且属单点业务缺陷时才进入独立修复流（跨模块状态错位或三方库问题只给建议、不提 MR），前置校验仓库写权限，生成的 MR 100% 由研发人工 Review 合入。

3.4 上下文与多仓源码底座：巧妇难为无米之炊

拿不到事发版本的真实代码与上下游变更现场，再强的模型也只能输出正确的废话。打穿非 Monorepo 千余仓库的物理割裂与网关、实验、开关、CDN、监控等十余个平台的跨团队边界，沉淀让机器无障碍读取全栈现场的上下文服务，才是跨模型周期长期复利的硬资产。

1）非 Monorepo 千仓源码聚合

快手大前端除各端主仓外，还分布着 Android 840+、iOS 580+、鸿蒙 370+ 个二方组件仓与动态化 1150+ 个仓库（4400+ 业务 Bundle）。一条堆栈常横跨 5～10 个仓且包名与仓名无映射，纯调接口难追调用链、临时 clone 又太慢。我们在不改既有分仓的前提下构建了聚合源码检索服务：

* 构建期 Hook 归拢：子仓打包上报地址与 Commit，主工程决议依赖时自动归拢对应版本源码（Android 结合 source.jar 反解兜底），覆盖 iOS 100%、Android AAR 98.2%、鸿蒙 91.7%。
* 动态化权限归并：提炼 13 个顶级 GitLab 命名空间，一次性打通 95%+ 动态化业务仓（230+ 基建仓 100%）。
* 系统与框架源码缓存：纳入 AOSP 高频模块（覆盖 80%+ Native 系统栈帧），并缓存 HarmonyOS 多版本 ArkUI 编译态源码。
* 只读挂载检索 + 三级兜底：容器层只读挂载暴露类本地 git grep 与读文件能力防并发污染；提交历史查 GitLab API，个人分支走柯南 CLI 本地闭环，未收录闭源二进制自动反编译兜底。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=36581668&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F1gVUsotpT1WGZR3FsGElYF9ia5jIeCtg0ZHJylvAqmuhQwuC1dcIBfb90b5iaicnmP6oNKHPDLQnTur2iaySR5zzjib0uvATkruCSNvxZOEFtwT8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图 8：监控同源感知治理与非 Monorepo 聚合源码检索架构

2）跨平台监控数据的 AI 友好化改造

我们横向打通监控、网关、天琴、实验开关与 CDN 等十余个系统（100+ 种字段），将“给人点的接口”改造为“给 Agent 调的工具”：

* 批量化与落盘复用：合并多步“查列表→鉴权→下载解压”为单次脚本，在会话目录生成清单供后续阶段与子 Agent 复用，日志获取提速 50%，单环节省 60% Token。
* 高信噪比裁剪：剔除低密度原始数组，30+ 聚合维度仅留 Top5 占比，长结果只传文件路径。
* 可读报错与纠偏指引：后端返回明确错误原因，前端脚本锁死设备/版本必筛项并附带下一步建议（如遇上游 5xx 重试耗尽即提示切回堆栈与源码路径），使 Agent 自主恢复率提升近一倍。

3.5 端侧硬核基建：iOS KOOM & Android Omni Trace

相比单点触发的 Crash，OOM 与 ANR 属于跨时间窗演化的复杂问题，单靠崩溃瞬间的栈帧残影无从归因；而在资源受限的手机端侧，“信息采得全”与“线上开销小”又长期矛盾。实践中一个重要收获是：AI 不仅消费监控数据，也能反向加速监控基建本身的底层突破。

* iOS KOOM 线上内存图谱（采算两阶段解耦 + 兼容官方 .memgraph）：过去 Xcode 官方 Memory Graph 仅限线下调试，既有线上方案把“采集 + 建图”全塞进暂停所有线程的窗口里，堆对象一多停顿就达 1～2 秒，线上无法全量开启。新方案通过采算两阶段解耦——端侧仅采原始内存与必要元数据，将耗时的对象识别与建图剥离至离线后端，使线程挂起 P50 压至约 300ms、4 秒完成采集，支撑日均上万份常态化上报；配合 ZigZag 压缩仅用约 10MB 内存保留 10 万对象分配栈，离线重建与 Xcode 标准 .memgraph 对齐度超 90%。
* Android Omni Trace（systrace 线上化 + 转标准 Perfetto）：过去线上只有卡死瞬间的单帧堆栈，能看清全局调度与 I/O 的 systrace 因开销过大只能线下复现抓取。Omni Trace 在 AI 辅助下将采集与存储全下沉至 Native 层并用共享 mmap 规避闪退丢数据，把调用栈、调度、CPU、内存、I/O、Binder 等 10 大类 200+ 数据源搬到线上（单核 CPU 5% 以内、内存 ≤10MB）。在一例偶现 ANR 中，柯南逐跳串联整机可用内存与阻塞时序，查明根因是低端机内存紧张引发长时间换页磁盘 I/O 等待（Page Fault），并一键导出标准 Perfetto 供研发秒级复核。

两方案坚持对齐了 .memgraph 与 Perfetto 公域标准：相比自造私有格式，对齐公域标准既能直接唤醒模型的预训练先验知识，也方便研发用官方桌面工具直读复核。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=71cfb06b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F1gVUsotpT1VKEVXsnoTzUrumJmicmQgNrt4HXLHUd4vaVA2Ag7A1om8NzoicPlrUToz6HC4dZuxd10JOcoG9Pas72HJLSxhmGqJtUaYZtniad4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图 9：iOS KOOM 线上内存图谱与 Android Omni Trace 双端采集消费闭环

3.6 Agent 生产部署与观测：稳定运行和可观测

当模型编排、领域 Skill 与端云上下文底座跑通后，单次排障的深度得到了验证；但当柯南扩展为承载全公司告警应急与近千名研发日常并发会话的生产系统时，底层基础设施必须同时回答两个工程问题：如何让重依赖、长耗时的多轮会话在多副本集群里稳定跑住，以及如何穿透执行链路把调用、异常与成本看清楚。

1）稳定运行：环境与状态解耦

生产落地初期，单体部署很快暴露出发布慢、跨实例状态冲突与长任务误杀等问题。我们围绕“环境与状态分离”做了三层改造：

* 按变更频率拆分镜像与服务（解决发布重、耦合紧）：将体积大但极少变动的日志解析、浏览器与端侧符号工具下沉为基础镜像，轻量业务镜像仅打包高频迭代的主服务代码与 Skill，并将 Python 分析服务独立构建部署（同时统一对齐动态端口与沙箱代理连通性探针）。
* 多副本状态外置与会话锁（解决跨实例续聊与并发踩踏）：将结构化元数据写入数据库，原生会话记录与旁路事件写入共享挂载存储并支持对象存储备份；通过带持有者校验与自动续约的 Redis 会话锁串行化同会话并发请求，防止多副本同时读写同一会话文件。
* 滚动发布会话保护与任务级控制（解决发版中断、点停止无效与长工具误杀）：停机前先摘除流量入口、备份已落盘轮次；用“跨副本 Redis 停止信号 + 独立轮询”确保点击停止即时生效；在重型工具下载大日志期间暂停模型流空闲计时防误杀；并在 DeepSeek、智谱 GLM 等多级模型入口间自动捕获异常平滑热切。

2）运行可观测：穿透四层执行链路

在多轮自治系统里，某次工具报错可能已被 Agent 自主绕过，而分析跑完却在最后一步发卡失败，对用户仍是交付失败。因此我们将“分析完成且结果成功送达”定义为运行成功口径，并按 Turn、LLM、Tool、Skill 四层嵌套关系组织运行观测（其中 Skill 自加载返回起延续包裹其后的模型推理与工具调用，直至切换下一同级 Skill 或单轮结束）：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1a1f979b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F1gVUsotpT1XfJesKicibBr5knIOomjEfdTY87maxsp0gQBS44lOj6CUekbsIicicBpicvSJHlibBKbp4nqsmmTw182tORLicKBBOoiaMo1nJelicCGq8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图 10：Turn、LLM、Tool、Skill 四层执行与作用域包含关系

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=abe829f9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F1gVUsotpT1UqN8qorU6Hm5qdkCJepx5k2jF9bjohqaceyRkicZ0l4z8KmkmrRt6mCNBKHicv3ZC2ugm7I8RKelaqbWFdSjWJmib5iajV7C1kxxI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**四、总结&展望**

4.1 开发总结感悟：the beginning of infinity

回顾柯南一年半的演进，AI Coding 大幅降低了传统确定性代码的编写门槛，但生产级 Agent 开发也带来了新的工程挑战：

* 要拿捏概率推理与确定性边界——绑得太死会退化成僵硬的旧式 Workflow，完全放任又会在生产高压下失控；
* 要治理大规模自然语言资产——沉淀出 80+ 个生产级复杂 Skill 后，缺乏编译期静态检查，防语义冲突、防规则膨胀与回归验证的复杂度陡增。

过程中我们深切感受到，Agent 开发者虽不能直接修改模型权重，却在通过上下文供给、Skill 边界、运行护栏与评测飞轮，持续塑造模型权重在运行时的推理表现，最终目标是实现“好马配好鞍”。用一句话来概括，是乘法效应叠加复利效应： 

 柯南 Agent 实际效果 = [LLM 基座模型 × Context 上下文服务 × Skill 工程 × Agent 工程]反馈迭代

站在 2026 年底回看，结合柯南一年的 Agent 开发感悟与踩坑体会，我们对落地中的六个焦点问题给出快问快答式判断：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3dc5f200&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F1gVUsotpT1X29pg86FUutFlBnGLGJ5tQIOJnUfkawmPEH1r9VFIUdbBTTicoib389DaNByGcbkzASMSKFA5pBofsSaAibtibibykNzB1fiaOpeiauc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

4.2 未来展望：突破静态上下文极限，走向动态环境验证

坦诚而言，柯南目前仍有三方面局限：一是面对横跨十余个模块的超长链疑难问题，推理偶发上下文压缩失焦或受限于模型能力，导致多次运行结果波动；二是多信号交织的复杂系统资源型卡死尚未实现完全稳定的自动归因；三是跨全场景的统一离线评测集仍在完善，自动修复补丁的业务副作用仍依赖人工把关。

我们认为，静态上下文（日志 + 源码 + 监控快照）最多只能把线上问题诊断推向约 90% L3 采纳率的渐近线；下一阶段，我们将重点补齐「动态环境验证」闭环，并开放泛稳定性生态：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=605d3f5e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F1gVUsotpT1WadTGDT5QMxiaXb6vIQhwg4TqGibGmDqABUg7hUuNXNJ5BGgkyzyyz7SxDrGKYdmGttGQribyL3mzolNRfXog1AarDSsBzYTAc40%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图 11：从“静态取证诊断”走向“动态环境验证”与“泛稳定性开放底座”

从早年刀耕火种手写各种端侧监控 HOOK、手撕各种疑难问题，到今天看着柯南在凌晨告警群里 3 分钟拉齐跨栈证据、核验开关源码并自动挂上安全气垫，我们愈发认识到 AI 的强大，但依然想说：Code is cheap, show me the bug-free product.AI 提速带来的系统复杂度，终究要靠严肃工程底座支撑下的 AI 与人协同驯服，而柯南也在持续为此贡献一份力量——从真实业务生产场景出发，一个案例接一个案例把数据、源码和运行时底座啃透，就是工程师穿越技术周期的最大底气。

**五、团队介绍![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=71fd8e92&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_svg%2FZqDaDiccbgkjkXh51mrAMoT3ZCACkYnlug8cUETdh9Day9fNPrUxPnf16aImK9XpkTCvMufrR9HiaPqbFKCRMxoMlZmAlwZCog%2F640%3Fwx_fmt%3Dsvg%26wxfrom%3D13%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D1)**

快手主站技术部是负责快手 App 和快手极速版 App 的核心业务研发团队，服务于数亿用户每天时长上百分钟的使用，专注于打造极致且高效的生产、社交、消费、直播、运营、增长、孵化等业务研发体验；同时也是快手最大的技术部门之一，拥有业界资深的大前端、服务端等团队，承担着核心业务需求迭代、超高并发服务开发，春节、奥运、暑期等大型活动工程技术保障，以及业界领先的基础技术建设等任务。

如果您对稳定性、性能优化、跨端架构感兴趣，欢迎加入我们，与行业最前沿的技术实践同行。

联系方式：cuitong@kuaishou.com

#### 【活动推荐】

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=f00206d9&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg2NzU4MDM0MQ%3D%3D%26mid%3D2247501793%26idx%3D1%26sn%3Dddf114beb8321f04f511e942715750ba)
