---
title: "刚刚，Anthropic公开内部Sub-Agent+Loop最佳实践"
source: "PaperAgent"
category: "人工智能"
score: 80
published: "2026-10-25T10:29:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512983&idx=1&sn=8efcc860529c324380eb2502adee3928"
tags: ["Anthropic", "Sub-Agent", "Agent架构"]
---

# 刚刚，Anthropic公开内部Sub-Agent+Loop最佳实践

Anthropic博客称单主Agent Loop加渐进式披露技能工具，在多企业部署中优于多subagent编排且成本延迟更低。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512983&idx=1&sn=8efcc860529c324380eb2502adee3928)

## 内容

PaperAgent 2026-10-25 10:29 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=35bd07c2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCLXh4O8rr1FfCIgFJ6iaJ9jTQTkEGMQ49oUcbW8t7AYnMWCjGSnfA4nxKWmyamKVjZHyMQUSCJKcePjdvUJFT7ILzeckIHtibms%2F0%3Fwx_fmt%3Djpeg)

大家好，我是PaperAgent，不是Agent！

**Anthropic**官网发了一篇很不错的Agent工程实践blog，主题只有一个：**subagent 不是越多越好**。[Agent记忆的尽头尽然是RAG](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512942&idx=2&sn=295a3e81ba8fc8b579d98bc59f6b4592&scene=21#wechat_redirect)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=485a2dd4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCWk4hl5SGaD7pXib86ULaaaKXfykqz5arvET3qtDdoPbY8AgubiaaUXqXtoy4deYMastdU0x58sHOpKTTsWu1rm0icpX4VjYoKqQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

在多个企业级部署的对比中，「**一个主 Agent Loop + 渐进式披露的 skills 与 tools**」在质量上同时跑赢了「一个 prompt 包打天下」和「多 subagent 编排」两种设计，而且**成本和延迟往往更低**。

![多 subagent 架构与单 Loop 的对比示意](https://wechat2rss.bestblogs.dev/img-proxy/?k=93e84d9b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwD37mAwNoYM1yacqKna6CjzicVw0vmpUFBqeJcljkZicsA7PCeqnFR42MGnTnGVcIicQqY6U0yQjMhjia1tV8O80I9Xm8e6UjkLFOs%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

多 subagent 架构与单 Loop 的对比示意

有一家公司甚至发现，自家客服 agent 里的十几个专员 subagent，让统一的品牌体验几乎无法维持，延迟还在伤害用户体验。

## 一、agent 架构长成了组织架构图

先复盘了大型组织建 agent 的经典路径：每个团队各自做一个 agent，中央平台团队再在上面盖一个 orchestrator。看起来最省事，实则立刻引入一堆麻烦：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5663deff&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwA7IyCyNHOKbJqOIBrqc8iaUWRko7iaLxZunXDHicGgaEJZEaUt56SLnibyGqiaQp4JrGGyv7h80zvjiaukreJ6sQSOYUicgCN6iaQibKLQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

* **上下文管理**：agent 之间来回传话，细节在交接中丢失；
* **subagent 泛滥**：每个团队都发布自己的 subagent，最后上百个互相重叠、没有标准、没人认领；
* **Frankenprompt**：每个团队往系统提示词里加一句话，规则互相打架，语气前后不一；
* **评估各做各的**：每个团队只优化自己那块子任务，没人对整体质量负责，领导层看到的是被稀释的分数；
* **延迟**：有客户把多 agent 框架和单 agent loop 放在一起实测，后者**运行速度快了约 2 倍**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=771a9934&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBUxInjwjs0dUIfqnUtJfGicFwv59khMFiacjPJibmloqiaQKWcmryMkFDypOL6yj3ZyAOOuMdaQN1VHMJ0RvYyTWDCqoyicLX7cLiaM%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Anthropic 把这种现象归结为康威定律在 agent 领域的复现：**agent 架构变成了组织架构图的复印件**。更常见的设计草案是一套熟悉的老五样——意图分类器、固定多步推理流水线、用户分群、独立推荐分支、再叠一个多 agent 编排器。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3be3f1d8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDmNnnAMmTem6wgRMaZuZLBbiaem8bvkp2SJ9cMdYAictH41yl25wOp7EvF6LgibNxGWgVwMQfW2DB9t6FicjrMyneE3tNqsMs3ibKU%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

而反馈往往是：这些结构做的大部分工作，模型已经不需要别人替它做了，**一个清晰的系统提示词、4 到 5 个薄薄的数据工具、加上严格的输出护栏**，就能覆盖绝大多数场景。

## 二、解法：单 Agent Loop 加渐进式披露

那正确的姿势是什么？文章的答案是**渐进式披露**：上下文通过 skills 渐进加载，工具通过 tool search 渐进加载——agent 平时只看到简短描述，真正需要时才完整载入。

![按问题类型拆分 agent 会陷入「传话游戏」，每次交接都损失信息保真度](https://wechat2rss.bestblogs.dev/img-proxy/?k=122c607a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBSmwCRRwNgrvQ5h9hiaPGmROX1D06dGtibZZwWLLW5QwcvwgWk2aZqhmP90O4DAQcvzeRYQvsTVUjHGTUfuvdDHm12wFF33nRck%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

按问题类型拆分 agent 会陷入「传话游戏」，每次交接都损失信息保真度

支撑这个方案的有三个理由：

* **共享上下文产出更好的答案**：长运行的 agent 把多个任务的上下文放在同一个窗口里，能看到每一步结果的模型可以把它们串起来，比 subagent 递回来的一堆摘要丰富得多；
* **渐进式披露治上下文膨胀**：不必把所有东西塞进一个超长系统提示词，当初拆分 subagent 的主要理由随之消失——Anthropic 透露，Claude Code 面向更强模型的系统提示词\*\*砍掉了超过 80%\*\*，其中就包括 skills 与 tools 的渐进披露改造；

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=483514c0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwA7asm1HvjuDicw8jLUKt1VZV191ZfvaI7yic53nYfR6FGlJXdfL9OUcKibe0UWQIicGe75Bc0Lwpuh4WYcAvRk9icx6Tnp3ib1jcRH8%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

* **模型本身变强了**：从 Opus 4.5 开始，单 Loop 能管的事远超多数团队的预期；Opus 5.5 和 Fable 5.1 的思考无法关闭，新一代模型边做边自述进度、边自查，让框架里的不少组件变得多余。

单 Loop 的具体形态也很明确：**一个模型、一个上下文窗口，跑开放式 tool loop**，harness 只管预算——轮次上限、成本上限、写操作门禁。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fd278870&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCIKJke8ca9dmuJnu8N9ggrXFDg7ib47NOOYMMdC9qL6MyzX6bTCYG5OZYzAsOTII88iawZB8N4PiaD6icLpXCUFaWMt0Wy0nX1ULo%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

每一轮模型批量发出 tool call，harness 并行执行后把原始结果还给同一个模型，由它决定下一步：再来一批、问用户、还是给答案。计划由模型在第一轮写进上下文，并随结果随时修订——**写计划的模型就是执行计划的模型**，这是与 orchestrator 方案最本质的区别。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ff44e407&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwABP9FdzPk5jcHx4QL1CviaEOy4pfaE0OcEiaaTsH4jTCED4KqEqTquicibY3ogkqMoT2XP4npicqYrcrWic6OtfftdvAqTIehNiazK3c%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

当然，subagent 并非一无是处。给了三条该保留的情形：**单 Loop 因上下文膨胀出现可测量的性能退化**；**多个任务需要并行、且用完即弃的干净上下文**；**单个 agent 选不对工具或系统提示词里指令互相冲突**。研究前沿场景同样适用。

## 三、落地：评估先行，一次只折叠一个

已经有一堆 subagent 在生产上跑着怎么办？文章给出的迁移路径突出一个「稳」字。

![把 subagent 逐步折叠为 tools 与 skills 的过程](https://wechat2rss.bestblogs.dev/img-proxy/?k=95ab0d3e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwDzPLPsGVb4PdOqZPqhvqZ7mfRLWSaEd7eqOiaBKhib8A4pNibYftQNzoNVkyFiaS3INWyLUOxbdZTucQycfMehmPHnWtQxFezvsow%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

把 subagent 逐步折叠为 tools 与 skills 的过程

**第一步永远是建评估。** 一套由中央团队拥有的端到端 eval 集，加上每个 skill 自带的小评估集，哪怕只有 **10 条黄金样本**也够起步。还在用 orchestrator 时追踪路由准确率；折叠之后，改看 agent 是否加载了正确的 skill、调用了正确的工具。

**然后是三种折叠姿势，按深度递进**：先合并耦合紧的领域 agent——串行调用、碰同一份数据、经常一起被调用的专员，合成一个；再把保留的 subagent 当 tool 调用，主 agent 始终握着与用户的对话；最后彻底把 prompt 变成 skill、把 API 调用变成 MCP tool。

**节奏上，一次只折一个，折完做对比。** 文章举了个很实在的反面案例：在一个客服 agent 样本上，折叠确实降了延迟，却搞坏了一个本来能通过的流程——主 agent 拿着订单查询工具自己就把答案编出来了，没有去问物流专员确认送达日期。更麻烦的是，**这个问题跑两次只出现一次**，所以每个评估任务都要多跑几遍。

多团队共建的模式也随之改变：各团队的所有权**从 agent 转移到 skills 和 tools**，中央一个小团队守住系统提示词和端到端质量。工具要**按用户意图分组**而不是一个 API 一个 tool，因为系统提示词里工具定义一旦超过 **30 到 50 个**，工具选择就开始退化。配套还有一串开箱即用的工具链：**migration kit** 把评估与迁移串成引导式工作流，\*\*/claude-api build-eval\*\* 建评估集，**prompt-audit** 找出为旧模型写的过时指令，**hillclimb** 对着 eval 迭代改进，**cost-optimize** 逐项压成本。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=6721fdcc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCOuOjMVRyMo9rnQ8JBedaMCdnGI4Alyc7Iy6UyakQF9fmx88HR1UUUyiaWsdU54tmGPt5bWDT5V79nia12OiaGqAsibw3RsR2PVaM%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

## 最后

**比起任何一种架构，更重要的是架构背后的原则——测量，一次只改一处，留下经得起检验的。** 随着模型变强、agent 跑得越来越长，越来越多的 subagent 可以变成 skills 和 tools，但这件事不必一步到位：建一个小评估，折叠一个 subagent，分数变差就留它继续当 subagent，然后循环往复。

```
Building agents: When to fold subagents into your main agent loop    
https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop  
https://www.langchain.com/blog/choosing-the-right-multi-agent-architecture
```

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=4e2b7de9&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247512983%26idx%3D1%26sn%3D8efcc860529c324380eb2502adee3928)
