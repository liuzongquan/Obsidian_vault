---
title: "Anthropic新作：挖出了AI Teams落地的最大瓶颈"
source: "PaperAgent"
category: "人工智能"
score: 82
published: "2026-11-27T11:55:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247514006&idx=1&sn=6389594cf7db84429bb030c89f2b6172"
tags: ["AI Teams", "多智能体协作", "Claude模型"]
---

# Anthropic新作：挖出了AI Teams落地的最大瓶颈

哈佛与 Anthropic 研究显示多智能体团队在败血症分类任务上性能比单 Agent 最多下降59个百分点，瓶颈在系统级责任设计。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247514006&idx=1&sn=6389594cf7db84429bb030c89f2b6172)

## 内容

PaperAgent 2026-11-27 11:55 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c5d99284&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAAw5YFGbibg5GZOW8vmRYtry6hllxGkESIw8T8Cz9oWPcCbzficibInwlDyibUFhQCHib9EhUaq4p8NmJUWgvIaEw8U4BN4Vibkib43E%2F0%3Fwx_fmt%3Djpeg)

大家好，我是PaperAgent，不是Agent！

**AI Teams不是简单加Agent**，哈佛&Anthropic等最新研究显示：多智能体协作卡点落在系统级负责人身上。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f14606a7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDUDoj1Jajrh56gVoS5aLjhv0p7sL7uEsJbIuWe5QBkCViaafC0OfdkzxyLwC5PibjQJdwc7jZpwxGqDDBSIXY2NEpfSdqz7Bmks%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

单个 Agent 表现可靠，组成团队后却可能交出更差的系统。问题不一定出在模型能力，而可能出在**任务被拆开后，整体目标无人负责**。

*magelab已经开源：多智能体LLM系统的编排和实验框架*![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0f63d5a6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAmCXENJMSMctumrL6N9K1AeW1Ugl4qvnymjH3ictOxQFIdvKUBbfKXohyqA3qE9hpiadOgWem6FEmicUp5ccAPteLaObkMic4NkjM%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

测试了五个 Claude 模型（mythos-preview）、两个软件工程任务和十类咨询方案任务。它最值得 AI Teams 开发者关注的结论是：**协作效果不仅取决于 Agent 数量，更取决于责任、权限与信息流如何设计。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=79ce856f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBJ46jicUwJNCmFEv2rHxxFrslZJ1ZdWPokic9FtAiaAgNZJZFicbgWyylgJPJ7Fz6gnkicr7h1VhZseB6790yuAySkCrjPy3hL2YU0%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

## 从单 Agent 到 AI Teams，变化的不只是人数

基础团队由 **1 个项目经理和 8 个编码 Agent**组成。经理拆解任务，编码 Agent 分头实现，共享工作区，但成员之间默认不能直接通信。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=186b2c95&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwARNlibXYAnEqZIP3tfR1PzfXoyvYKyZom9l2DpXU4uN7Epw8oG15EuUFoPZCOzGnfGYOaTcVbdau50Wx0wYmDlncX8PkgZh7nM%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图 1 中，柱形低于零表示团队弱于单 Agent。败血症分类任务上，多 Agent 基线相对单 Agent 的下降幅度分别为：**Mythos Preview 约 59 个百分点，Opus 4.7 约 36 个百分点，Opus 4.6 约 35 个百分点**。

这意味着，**更强模型并不会自动修复团队结构问题**。

## 多聊天、多评审，为什么不等于好协作

直觉上，让 Agent 多交流、互相检查，应当能减少遗漏。论文系统测试了群聊、普通评审和系统目标评审，却发现它们的效果并不稳定。

![图3：推荐系统任务中不同团队配置相对单 Agent 的系统目标得分变化](https://wechat2rss.bestblogs.dev/img-proxy/?k=764fed47&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwA4hKIKoqgzHd9ibvt4icnibPkjnv9UcGYbQQHJFT7gGQMBNnCjoxibnakLLLWcEYq6ibeu97sjm5Ofh1FibGThOOEqboBJN3PMIklpQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图3：推荐系统任务中不同团队配置相对单 Agent 的系统目标得分变化

推荐系统任务呈现出同样的组织问题，但模型排序发生了变化：

* Mythos Preview 的团队差距最小，约为 **3 个百分点**。
* 其余多个模型的差距集中在 **12 至 17 个百分点**。
* 群聊在部分模型上有效，换到另一模型或任务后却可能失效。
* 评审更容易检查模块是否完成，未必能发现集成后的整体问题。

因此，**增加通信带宽，不等于增加系统级认知**。如果每个成员仍只对自己的子任务负责，更多消息也可能只是更热闹地局部优化。

## 责任扩散：整体目标掉进模块缝隙

把关键机制概括为**责任扩散**，并拆成两个断点：

1. **发现断点**：成员只测试自己的模块，没有运行完整的端到端流程。
2. **行动断点**：成员看到整体问题，却认为应由别人处理，或者将问题合理化。
3. **结果断点**：局部任务都显示完成，最终系统却没有达成整体目标。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f0cc7404&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwB76I7GAL8HFf7y4YrqhKZcjnkH1lPNqGO5Z5uLxqiaOiczJnFobxnpNbukJCQiaGib5sRs8nSU5s1pialc2pO2K6FZWiciaS9beCIPtY%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图 2 显示，多 Agent 基线不仅更少测试完整系统，在发现问题后也更少主动修复。相反，指定负责人以及负责人加共享规范的组合，能明显恢复测试和修复行为。

Table 1 进一步量化了这条链路。在败血症任务中，测试、发现和修复三个行为可以解释：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7f2c8ecb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwDVTa2NoDo0j2C10zwJzxPZwKx7pu264wbz7AKz6yokdRdj2ibcl38prGIqC66fJFWYe411XHbKSvaTsicYpvFJh1y4xjHXKeN1A%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

* 单 Agent 相对团队基线差距的 \*\*84%\*\*。
* 指定负责人方案收益的 \*\*76%\*\*。
* 群聊方案收益的 \*\*74%\*\*。
* 组合方案收益的 \*\*62%\*\*。

不过，这些中介行为是观测变量，而非随机分配变量，**统计解释不能直接等同于因果证明**。

## 真正有效的组合：明确负责人，也明确共同规范

最稳定的方案不是继续加 Agent，而是同时补上两种组织能力：

* **系统级负责人**：拥有跨模块检查和修改权限，对最终整体结果负责。
* **共享系统规范**：在任务拆分前写清整体目标、约束和验收标准，并同步给所有成员。
* **组合干预**：负责人解决谁来行动，共享规范解决依据什么行动。

![图5：咨询方案任务中独立负责人与共享规范的跨场景验证](https://wechat2rss.bestblogs.dev/img-proxy/?k=e276b548&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwC7ibXo4oMYOJzIQyqqCZz65KVJUxIA18rCz38b8Uqej6Eib1t9oBblyJh82wH7tcvQSoibtxoPjgZOeMxYk22ia8Uy0SOfg5UaHS0%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图5：咨询方案任务中独立负责人与共享规范的跨场景验证

这一思路还扩展到了咨询方案生成。在 Opus 4.1 上，独立负责人方案超过单 Agent 基线，负责人加共享规范的组合表现最好。说明它不是只对某个编码任务有效的提示词技巧，而更接近一种**可迁移的组织设计原则**。

但边界也要看清：实验仅覆盖 Claude 模型家族，部分结果依赖 LLM 评分，不同任务上的机制强度也不完全一致。

## 工程落地：把 Multi-Agent 当作组织系统设计

* **每个局部任务之外，必须有一个整体结果所有者。**
* **负责人需要跨模块权限，而不是只承担协调名义。**
* **验收必须包含真实数据上的端到端测试，不能只看单元测试。**
* **评估团队时同时观察均值与尾部表现，避免被少量成功运行掩盖。**

![图6：不同干预方案的系统目标收益与 API 成本对比](https://wechat2rss.bestblogs.dev/img-proxy/?k=7100dd92&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCLH1HXD1tnq8SiaicMEQRl7KoowL0iamf0zv4WfFefsQQfrsWialDAImAyDBdRc670sYJD6EAg0mT0gyeBzpXd7LHfrz455bCytKA%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图6：不同干预方案的系统目标收益与 API 成本对比

**AI Teams 的关键，不是让更多 Agent 同时工作，而是让整体目标始终有人发现、有人决策、有人修复。** Multi-Agent 的竞争焦点，也会从角色数量转向组织机制与验收闭环。

```
Aligning AI Teams  
https://arxiv.org/pdf/2611.17820  
https://github.com/safety-research/aligning-ai-teams  
https://github.com/sidsrinivasan/magelab 
```

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=2279e0ca&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247514006%26idx%3D1%26sn%3D6389594cf7db84429bb030c89f2b6172)
