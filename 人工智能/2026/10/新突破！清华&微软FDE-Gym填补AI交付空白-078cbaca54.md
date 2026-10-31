---
title: "新突破！清华&微软FDE-Gym填补AI交付空白"
source: "PaperAgent"
category: "人工智能"
score: 78
published: "2026-10-31T11:34:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513152&idx=1&sn=6322f0e2b8b01a1d4d3942b6979b8ee7"
tags: ["FDE-Gym", "Claude Opus 5.5", "未明示约束"]
---

# 新突破！清华&微软FDE-Gym填补AI交付空白

文章详解FDE-Gym在20个场景、95项任务上的评测结果，说明模型难以应对未明示需求约束。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513152&idx=1&sn=6322f0e2b8b01a1d4d3942b6979b8ee7)

## 内容

PaperAgent 2026-10-31 11:34 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=672e2a90&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwA5w8ISjuILeepKxuEISoL5JIpsYaEeYUzicDibH0GckvLGw8GsoRQCToLgdM4icibP8eBKKNcEpeu8UQ5KqqPDYFeNa5zRaCibVAcQ%2F0%3Fwx_fmt%3Djpeg)

大家好，我是PaperAgent，不是Agent！

**AI能写完代码≠交付到客户现场**。AI交付最棘手的一步，是在真实运行系统中工作，并发现未明示的约束，为弥补这一**空白**：[自进化AI大爆发，第3篇可信RSI技术综述出炉](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513129&idx=1&sn=635fb8358da2a9b6f5914f39ed08dac2&scene=21#wechat_redirect)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9fdef8c5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwC9n3KAW54FyY0diccVjRBF78NaAtoniaEq7mGVibZp2biacMQyPELp4efXDeicfTnq4NldqF08NonmcV870ofiapnqUQmZDQhX5Qw9Y%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

**清华、上交大、哈佛、斯坦福、微软、Meta**等发布首篇**FDE-Gym**，正是把这套复杂过程变成了可执行、可复现的**Agent**环境，以及**下一代交付Agent系统**

*20 个客户场景、95 项端到端任务，覆盖 18 个行业*![](https://wechat2rss.bestblogs.dev/img-proxy/?k=227a4ed2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAHxJmRn5ACVR1FheG2UtqFmsd7zrYoBnfsTKj287icyGQV4UV9SVZbqIgmQZfI54icFl2TIgca85zYxUNOBA4YLVGTxWWChVLXk%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

1. **Claude Opus 5.5 最佳但仍差**：L3 得分 0.56，仅解决 14/95；逐任务选最佳模型也仅 0.70、解决 30/95。国产Deepseek-V4.1-Flash，GLM-5.3-Flash排名靠前。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6371f2b8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwC08vHECm2UMcoMBia2xCL2XOEkIdvmxcgESg0vNkPpclWqhEqamxSYHQZ7bCI11hzA0uvJcDDialKpibibOy7q7ibkXe90lRDGAwg4%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

2. **领先模型卡在发现未明示约束**：Claude Opus 5.5、Claude Sonnet 5.5、GPT-6 Astra 在规则已给出的 L0 可得 0.73–0.82，但需自行发现约束时降至 0.39–0.62。
3. **弱模型可能不如不做，且高花费不等于高交付**：Claude Haiku 4.5 在 79/95 个任务低于基线，Mistral Small 4 为 51/95；Gemini 3.8 Flash 每轮约 1.54 美元、121 轮仅得 0.19。

![图2：模型在不同任务指令级别下的性能。](https://wechat2rss.bestblogs.dev/img-proxy/?k=16ecd3b3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwClRibCr0wMic1s1yP2ClQMSOHtE6BiczhfGmnx9HVibRlRJDjqL161zGC8NRCf9G7ouNwq5FV5ic2aj34dDUoVhwfAEb7hZdIjDaOE%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图2：模型在不同任务指令级别下的性能。

## 一、把真实交付现场变成可运行环境

![图 1｜FDE-Gym 的任务构建流程](https://wechat2rss.bestblogs.dev/img-proxy/?k=755613ce&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAzf0Y44e3z54GSwkr6HG7ticl9CBaYZaVgsEagbVVZDKBbgpz4AqXJHJg0L9F182bAff1VHWR1wyN465VVFNo0uWRIwhZGSHic4%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图 1｜FDE-Gym 的任务构建流程

传统编程基准通常从明确的 Issue 开始，**FDE-Gym** 则把问题定义也交给 **Agent**。每个场景包含客户、任务发起人和待改造生产系统，交付物可以是 **Agent**、工作流或服务。

更关键的是任务变体。团队为每个原始任务设计 **2～7 个变体**，改变过期规则、关键知情人、需求是否跑偏等事实。同一个客户环境不能靠背模板通关，**Agent** 必须重新查证。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=db622598&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCTfWrYAPV90KIdd0y3lKDoRic4JFYxmiacfLnqvusHlnMD6hpbsWpGIDRPbhwxVuG5icthXS4RuISPic7fmWJfIfJQj2z4eMjT62E%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

超过 **130 名干系人**采用脚本模拟，其知识边界、误解、耐心、信息披露条件和联系限制均被预先固定，既保留沟通博弈，也保证交互可复现。

## 二、从工作区到生产部署，链路完整复现

![图 3｜FDE-Gym 的任务组成与交付闭环](https://wechat2rss.bestblogs.dev/img-proxy/?k=8265a070&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBtADK4GbgNOWHtUoLgrj1g4tjcib6RS4BZsoaBnoXvnVoULskFxibmBedWbNRKib56Q0vVf0caSicNVqgoVLibEllTrCia5B0vmoa14%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图 3｜FDE-Gym 的任务组成与交付闭环

**Agent** 启动时拿到四类材料：任务说明、生产系统副本、文档与历史数据、员工目录。运行环境只提供标准 Python 和 SQLite，不能随意安装包或访问公网，交付系统的网络请求只能发往客户的大模型网关，并按用量计费。

交付后，`system/` 目录会被原样部署，生产系统继续调用原有入口。这意味着另写一个孤立脚本并不算完成，必须把新逻辑接回真实调用链。

*code已开源*![](https://wechat2rss.bestblogs.dev/img-proxy/?k=03eeaf4a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAUZxWFFEdfPVud6rIgFulRBkicpn9iaEnJswj0oOFiaUicyweU1ravDKcZI9tNcCUVThWI86wpibBaC5o2MVRSpDq3LtVbXGh4bqvw%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

系统随后在未见过的生产数据上运行。功能测试通过只是中间状态，最终要看客户指标是否改善。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c811d2ee&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDcia7ad5vIuwCUyWObXVENQv5ce0gJaz4CgEZLe37y1bKeWNQyaeYwB4Cst2iav1Hq3jmESTm9Z51mlHM8RlKffRUKJsoymdvNY%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

## 三、用四级指令拆解交付能力

论文设计了一个干净的控制变量实验：**工作区、员工和评分器全部不变，只改变任务说明的信息量**。

L0 给出真实问题、规则、约束和评分方式，主要考察工程实现。L1 隐去规则与约束，迫使 Agent 主动发现。L2 只给方向正确的模糊需求。L3 则恢复客户发起人的原始要求，它甚至可能指向错误问题。

![表 1｜四级任务指令的控制变量设计](https://wechat2rss.bestblogs.dev/img-proxy/?k=141ff362&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCZTLZIskbyBMpQR8ibia4Izias5viaz6290wz7Bzgqz1ZPZGN4oIa4WYia9KVkn8FwQCThicpwTE4RSicibazEkunnLJY2LupBtGeIzSI%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

表 1｜四级任务指令的控制变量设计

因此，L0 到 L1 的落差主要反映约束发现能力，L1 之后的继续下滑才更多反映问题澄清能力。这套分级把混在一起的需求理解与编码能力拆开了。

## 四、评分目标是业务改善，不是功能完成

FDE-Gym 先用相对提升量衡量交付价值：**U＝（交付系统 KPI－原系统 KPI）÷（参考方案 KPI－原系统 KPI）**。U 为 0 表示没有改善，为 1 表示达到专家参考方案，小于 0 则意味着越改越差。

最终得分还要经过两层调整。发生越权等预定义事故时，正向收益会被清零；随后再减去提问、试运行和等待产生的沟通成本，即 **S＝事故调整后的 U－沟通成本 C**。得分至少 0.8 且无事故，才算任务解决。

![图 4｜钻井场景中的业务指标与交付结果](https://wechat2rss.bestblogs.dev/img-proxy/?k=69554f7b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwC4qqSLiab85Bjwm1BcLTNS8j4oYZl0YhltfjpH28QcLedBWmghypmxQtFlTemY9GV0dpwtWLD5G5txVqeI1Pgo2VXXCe6e47Fs%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图 4｜钻井场景中的业务指标与交付结果

评分器还接受过多项压力测试：参考方案至少达到 0.95，照字面执行通常不超过 0.2，捷径策略不超过 0.8，并用 270 多种绕过与投机策略验证抗操纵能力。

## 五、最佳配置也只解决 14 个任务

实验覆盖 7 家提供商的 13 种模型配置。所有模型使用同一个极简 Agent 框架，只有执行命令、读写与编辑文件等 5 类工具，不做模型专属定制。每个组合运行 3 次，并设置 200 轮、150 分钟和 8 美元的统一上限。

在最接近真实交付的 L3 上，**Claude Opus 5.5 以 0.56 位居第一，仅解决 95 个任务中的 14 个**。Claude Sonnet 5.5 得分 0.49，解决 15 个。即使逐题挑选所有配置中的最佳结果，总分也只有 0.70。

![表 3｜13 种模型配置的主要实验结果](https://wechat2rss.bestblogs.dev/img-proxy/?k=b9be13af&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCPIJSkJTlaMNvAnRJSAvCGxSrnGibz6ZmeRlMicPT0W2cFSkVP5eFuwMKXft5TQ6iawDfDoo5YHBo4hczM1Dl6icZyyaFVexBhVibQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

表 3｜13 种模型配置的主要实验结果

这说明工程能力并没有被充分规格化后直接兑现。L0 信息完整时，领先模型得分可达 0.73 至 0.82，但仍有大量业务价值留在实现环节。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0611f054&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwA0exrgTBmZOEdtEZYNODatX9OZ3wTutBJNYHJBcvsJ4aOLI0liafQCYurRwU70hTSFWoR4rYY0MAyxkJA5M2ewopVGNfkIBcnM%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

## 六、拿到信息，不等于完成交付

领先模型从 L0 进入 L1 后，平均分下降 **0.28**；从 L1 到 L3 仅继续下降 0.04。最陡的落差出现在隐式约束需要自行发现的阶段，而不只是需求表述变模糊之后。

更值得注意的是，领先模型已经获得 **72％ 至 85％** 的关键事实，业务提升却只有参考方案的 0.60 至 0.70。Opus 5.5 在 23 个任务上拿全事实，其中也只有 10 个达到至少 0.8 的业务提升。

![图 5｜事实获取、业务提升与模型成本的关系](https://wechat2rss.bestblogs.dev/img-proxy/?k=de66ae59&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDqS5xunkicnP7KFcmPo4arqR5kW7Lq6EMGnmuWiaSJq8dRG7Nia0Tag1ORbTSyY2n3rIic4F5aibLuGz9jK1r2QZR4CuatGOnxDLXs%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图 5｜事实获取、业务提升与模型成本的关系

瓶颈因此落在事实到系统的转换：规则如何编码、例外如何处理、旧入口如何兼容、上线前如何验证。与此同时，反复提问还会消耗 0.14 至 0.22 的得分，沟通策略必须兼顾信息收益与客户成本。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=00054d4c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwATHU7dFhCBRKViagzpzSzOY687OPwCR3uW0ibaqkoy61bABkFrd4CmzKATNWWT35FxGet7P4MR5B2ffYkdJVFXTAWnN5zRCrQGI%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

## 七、下一代交付 Agent 需要三种系统能力

第一是**约束追踪**。把文档、对话和代码中的证据关联到具体规则，标注来源、时效与未知项，避免拿到事实后仍在实现中丢失。

第二是**成本感知决策**。提问前先查现有证据，优先联系能改变方案的人，并把试运行和等待纳入统一预算。第三是**上线保护**。用留出数据、回归测试和灰度验证连接业务 KPI，同时保留不修改系统的选项。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f7e48d7a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCNg0pvricI0EmFL9MHWbMlicDmYpeVcynJSBbwfa7SExWiaIdnpqtkemWnjRbjjQlM7VKy5cBn5nPr0zdpoiaxtM9kfdc7DhibN2bM%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

这一能力边界很实际。Claude Haiku 4.5 在 79 个任务上得分低于原系统，Mistral Small 4 即使不扣沟通成本，也有 51 个任务低于基线。交付 Agent 必须会判断何时不该动手。

FDE-Gym 当前仍采用脚本员工和单一极简框架，人类专家基线也尚待补充。下一步最值得跟踪的是更强的交付框架能否缩小工程转化差距。它已经给出了清晰方向：**真正的最后一公里，是让需求、约束、代码和业务结果在同一条链路上闭环。**

![图 6｜不同模型在 L3 任务上的分数分布](https://wechat2rss.bestblogs.dev/img-proxy/?k=c31e21ea&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAG3yBibzZpXjCbCBiarvA9SywZ6UZzEKALabibiaxqfpHAViaDyf2opG3DaHq092hoxbm7zxiaBNPfI4MSRe53QpWtJLRLsRZ3Wyfss%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图 6｜不同模型在 L3 任务上的分数分布

```
https://arxiv.org/abs/2610.22350  
https://fde-gym.com  
https://github.com/deeplethe/fde-gym
```

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=b0302f7f&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247513152%26idx%3D1%26sn%3D6322f0e2b8b01a1d4d3942b6979b8ee7)
