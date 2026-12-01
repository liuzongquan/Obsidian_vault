---
title: "微软Personal Agent全新可定制化Harness新突破"
source: "PaperAgent"
category: "综合"
score: 78
published: "2026-12-01T11:26:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247514141&idx=1&sn=a96fb69cc8ec281a580458999c9c7aa6"
tags: ["HyperHarness", "微软", "个性化Harness"]
---

# 微软Personal Agent全新可定制化Harness新突破

微软提出HyperHarness，训练跨用户共享的历史到Harness生成器，为用户生成专属执行层代码并已开源。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247514141&idx=1&sn=a96fb69cc8ec281a580458999c9c7aa6)

## 内容

PaperAgent 2026-12-01 11:26 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5145047e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwB9NjWZse1OicI1AYSYSTZLRVzmcmoBkzicq7uL8KqmTfKKxg0gfwtCuNS2m8YmzlRupJQwSyahE0FXHFugcPm2qtVYd7yGUtiadY%2F0%3Fwx_fmt%3Djpeg)

大家好，我是PaperAgent，不是Agent！

Personal Agent 还能怎么卷？更长记忆、更准检索，还是给每个用户微调一个模型？

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=354e0398&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAsSb8UjM5icYkQlRn2v7pK1oiajPZjdvib9H9hX4OMekoL0v9YsODDlnbvtatCCqrO0QzTic83cqnqHjXLiaWicyUJl9mXZ597O8qL0%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

**微软HyperHarness**换了一条路：让系统读一遍用户历史，一次性写出这个**用户专属的Harness**。

*code已开源*

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=59aff4d7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwALLuaOLeJaNdkNGr1mQSaB3eYMhdCoW14Mia4wEmoFnOM7VOd7d7xW9UMXvTQWawQdMtWejTyInsib9TcREfZeTtRvz6mcrxpjY%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

## 为什么个性化要改 Harness

Harness 可以理解为模型外面的执行层，负责记忆怎么存、历史怎么查、上下文怎么组装，以及回答时该听哪些偏好。

![Figure 1：从逐用户搜索转向共享生成器](https://wechat2rss.bestblogs.dev/img-proxy/?k=35d38972&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBubOwhJGNibxotZl94kEmjGnP97yU0XUIWoXW6qopiawWfKbAiaXE91DzbBcGYkogIBliasIYAXKcdjRTTzq3ZKiaicTF50t8a88ToQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Figure 1：从逐用户搜索转向共享生成器

过去的方案卡在两端：

* **共享流程**部署省事，但所有人都用同一套检索和摘要逻辑。
* **逐用户优化**足够灵活，却要反复生成、执行和打分，时间与 Token 成本很高，原始日志里的监督信号还很稀疏。

所以，真正需要个性化的不只是回答内容，还包括**得到回答的执行过程**。

## 核心做法：让 Harness 生成 Harness

HyperHarness 的关键不是产出一套更强的通用 Harness，而是训练一个**跨用户共享的历史到 Harness 生成器**。

![Figure 2：HyperHarness 训练与部署框架](https://wechat2rss.bestblogs.dev/img-proxy/?k=a115098f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAHUOs4bqCv9RnQZjXIWDE9qUaTcqwGU9ZJv8akvITjN6ta1plm8dXLPdibhvvRtAsNibTSy7tLx0aPj5Z9Vh9gNBBO05lanrkvA%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Figure 2：HyperHarness 训练与部署框架

面对新用户，系统先整理其获准使用的历史，再让冻结的构建模型写出专属代码。代码主要决定三件事：何时检索、保留哪些记录、怎样把证据转成回答引导。

*个性化答案：build a harness*![](https://wechat2rss.bestblogs.dev/img-proxy/?k=11a2b428&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwC5OT7HcCibxWy6DHllyMx3icNZfkIG1jmpKEVhlAoWdLalftGKQsFBGYGrWb85utGv1fd9GLTPegy105593cD4fSBDtnIhJF5vY%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

生成结果不能随意运行。宿主环境会检查接口、语法和执行行为，并通过受限 Python AST 沙箱限制导入、文件读写、循环和中间模型调用。

*个性化答案：answer a query*

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=18d4490e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwD7Bg0n9l1CkARPPQAyibjiayjdYGNRaJwaEUNgicxTBCg2x7qLqwevQKXs4mCOlUkica5G7zE2NC33XJLAe9N02apK3c2icomMRib1M%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

训练阶段则更巧妙：优化器根据一批训练用户的下游任务分数与执行轨迹，修改共享生成器里的提示词、历史处理代码和控制流程。**它不需要标准答案式的参考 Harness，也不更新构建模型和回答模型的权重。**

*个性化答案：deployment cost*![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2bbe5e92&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAr1jU2xuc45BnibNJZ6WHHCq8icuNtB6zRhw9qW6dx92kEamLMSxQnpHiccIRIBfxuJpuqqbYed8y6q0nNgh58ygFicyk72iaUTf58%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

部署时生成器被冻结，每个新用户只需一次构建，之后重复使用这份专属 Harness。

## 九组实验，七组第一

PersonaMemv3、Mem-PAL、MemoryCD 三个基准上，搭配 Qwen3.5-9B、Qwen3.8-27B、GPT-5.6-Luna 三个冻结回答模型，对比长上下文、BM25、滚动记忆、Mem0、Codex CLI、GEPA 和 Meta-Harness。

![Table 1：三个基准与三个回答模型上的主实验结果](https://wechat2rss.bestblogs.dev/img-proxy/?k=6ffd342e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBMoyMML3iaZpGbdPSWcB1icEBpQkiaWOAwJ22D3WLvKAduiaHURhTVJ6xF8OxdkJXicRLzdEJPQR6quN1RaiaekYK2zqnIhibrSLR0icc%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Table 1：三个基准与三个回答模型上的主实验结果

结果很直接：**九组配置中，HyperHarness 七组排名第一，其余两组排名第二。**

在 Qwen3.5-9B 上，PersonaMemv3 得分从长上下文基线的 48.56 提升到 **54.51**，提高 **5.95 分**；Mem-PAL 达到 **32.77**，比 Meta-Harness 高 **3.39 分**。

效率也没有掉队。MemoryCD 的对齐比较中，单次回答 Token 从 **32.51k 降到 3.15k**，减少 \*\*90.32%\*\*，任务得分仍与长上下文方案相当。

## 真正的个性化，还要适配执行模型

Figure 3 揭示了一个更有意思的现象：优化在九组实验中的七组减少了模型输入，同时提高任务表现。

![Figure 3：优化前后的输入、历史、引导与证据使用变化](https://wechat2rss.bestblogs.dev/img-proxy/?k=7e898f2d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwDT9YM05cv5cvW7y0OlDHvibaLEEDrRRKTgTt3Xyeja2L9PrF4RN6Ec7wmokPTLQRj4G4icakz6UW0qExHN9ia37AibSuo3IJaMIEc%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Figure 3：优化前后的输入、历史、引导与证据使用变化

以 PersonaMemv3 和 Qwen3.5-9B 为例，优化后得分提高 **7.96 分**，输入 Token 反而减少 **17.4%**，打包历史缩短约三分之一。**不是塞得越多越好，过滤干扰信息更关键。**

不同回答模型拿到的策略也不一样。MemoryCD 上，即使 Qwen3.8-27B 与 GPT-5.6-Luna 接收到相同历史，前者会采用更丰富、依赖证据的引导，后者则偏向简洁、静态的偏好提示。

这意味着 Harness 实际同时适配了**用户历史与执行模型的行为习惯**。

## 新用户泛化不错，但噪声仍是硬问题

为了排除记住训练用户口味的嫌疑，作者进一步按用户偏好聚类，让训练簇与测试簇完全分离。

在 Mem-PAL 和 PersonaMemv3 上，训练后的生成器稳定超过初始版本和全部基线，最高分别领先 **5.99 分**和 **4.22 分**。它学到的是区分长期偏好与偶然行为、组织定向查询等可迁移程序习惯。

但 MemoryCD 上迁移较弱。该任务本身要求跨领域迁移，再叠加用户群偏移，专用检索规则更容易过拟合。

![Figure 4：用户簇互不重合时的泛化结果](https://wechat2rss.bestblogs.dev/img-proxy/?k=e1aee737&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCh6GULtM3hDxZicsBaOfia5tv1zJbozbfuibEg8ibusWkejWiaQNhYZ74xicmdtmNdUwDGs1kZwwMArlmVRu8Tqe0GDAvGiaNTM807n4%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Figure 4：用户簇互不重合时的泛化结果

鲁棒性实验也给出提醒：只保留最近 10% 记录时，PersonaMemv3 仍高于使用完整历史的长上下文和 BM25；但在 Mem-PAL 中，50% 文本被无关目录内容替换后，表现比删除等量记录多跌 **9.16 分**。

**主动误导比信息缺失更难处理**，而且该实验仅覆盖每个数据集 12 位用户和一种扰动种子，不能直接外推到所有真实场景。

![Figure 5：历史保留与无关文本替换实验](https://wechat2rss.bestblogs.dev/img-proxy/?k=5a2889fa&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAds9IzhIiau2gRHPNf00obBXzhicaVLN7HM8WIaOxm63yb4xpGalEvANlgPjIoIbLjxiaFak8FCE7Uq5oibP6aKcBRSnJPOPUYRBI%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Figure 5：历史保留与无关文本替换实验

## 成本拐点出现，个性化开始落到执行层

共享生成器前期要付出训练成本，但新增用户的边际开销较低。在每用户历史上限 200 条的设定下，累计优化 Token 大约在 **9 至 35 位用户**后低于 GEPA 和 Meta-Harness。这个拐点依赖实验预算，不过清楚展示了摊薄成本的可能性。

![Figure 6：累计优化 Token 随用户规模的变化](https://wechat2rss.bestblogs.dev/img-proxy/?k=3bdc9ff7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCYTw28Via0OQU71csl05p5FqCt8yzDumbbZvAhudrZgBwdoEFhzgwaa6O6IfFbIYaIm0hzZyfknlmLxm8bAyQVuAadhiady0tnM%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Figure 6：累计优化 Token 随用户规模的变化

两个案例更能说明它究竟生成了什么。User 52 的兴趣集中，Harness 在排序请求触发偏好搜索，取回 3 条记录；User 93 的兴趣分散，系统则根据候选标签触发音乐搜索，取回 5 条记录。

优化后，两人的 Overall TEST 分别提升 **6.01** 和 **6.19 分**，推荐 NDCG@5 接近翻倍。不过，论文也坦承单次检索预算会让相近干扰项留在前五，生成代码并不等于问题已经解决。

![Figure 7：两个未见用户的 Harness 构建与推荐结果](https://wechat2rss.bestblogs.dev/img-proxy/?k=a2d7055f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDRzrdTjiaHVdBwn3ENQbolLibqcXkr08Hz2mMsJlD6WCXV5m3rE8VgvAAZ2AiaPW5ulfFVoiaGTJvgbt6DQNa7pic8XaOFGVOfmFKU%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Figure 7：两个未见用户的 Harness 构建与推荐结果

HyperHarness 最值得关注的，不是又刷新了某个记忆基准，而是把个性化从模型参数和用户画像推进到了**可执行程序层**。未来 Personal Agent 的差异，可能不只在于记住什么，更在于它为每个人选择了怎样的思考与行动流程。

```
HyperHarness: Learning to Generate Personalized Agent Harnesses from User Histories  
arXiv:2611.29062v1
```

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=ed7c54f8&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247514141%26idx%3D1%26sn%3Da96fb69cc8ec281a580458999c9c7aa6)
