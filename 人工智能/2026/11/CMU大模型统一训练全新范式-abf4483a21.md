---
title: "CMU大模型统一训练全新范式"
source: "PaperAgent"
category: "人工智能"
score: 82
published: "2026-11-02T11:20:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513256&idx=2&sn=1c5281ffe748c0f328037881d56fe05a"
tags: ["CMU", "统一训练", "MaxRL"]
---

# CMU大模型统一训练全新范式

CMU论文提出统一训练范式，用MaxRL将强化学习写成最大似然，与静态数据共享加权损失。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513256&idx=2&sn=1c5281ffe748c0f328037881d56fe05a)

## 内容

PaperAgent 2026-11-02 11:20 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8e5f676b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCUgd8NbkOib1iaTayccicqtibJlm5rXribeEyvNAscZDscxq1zjm9HQ3Yh632Q53WwGbgJcZcibgGRmhaneNCYbFSpUicYSBXOOn1PCQ%2F0%3Fwx_fmt%3Djpeg)

大家好，我是PaperAgent，不是Agent！

大模型训练通常像一条**流水线**：**预训练、中期训练、监督微调，再接强化学习**。每一站不仅换数据，也换目标、脚本和系统。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=661da9a5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBm4gbAVD0ojYYu5ABLTibIcHtZpRU2mN1AtoibxsjHQEIGF1Sx6gQgOHRTxeliciabp3PvIZt8qZsZUKaOemqM6FtWZ7aTPFw1eibo%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

**卡内基梅隆大学（CMU）** 这篇论文给出了一种更简洁的组织方式：**学习规则可以始终是最大似然**，真正需要设计的，是不同数据在模型整个训练周期内如何出现、混合与退出。

*code&model已经开源*

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8902cd78&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAgSqZBWnuicp3Cr4n22ThndBXWIrXdtvHVxETKQpZxK6GarkkrWxMR8ic4wrjhQllpdZibdwWpEkIgIQOOtxo41ibcpqp81TgOD5w%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

## 一、阶段没有消失，阶段边界被打开

**传统流程**把全部权重依次交给某一种数据，统一训练则允许它们重叠。网页语料、示范答案和模型生成结果，都进入同一个数据混合分布。

![图 1｜静态数据与 RL 生成数据共享加权似然损失，右侧比较相同总算力下的表现](https://wechat2rss.bestblogs.dev/img-proxy/?k=c1c9272f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBeKw4QE4ZsnlSicYGF8YFPUYJE0fOnyQRcqicHJM4by2LaWicopuuBBj3TELVN1yFe36pvyLedjga9icHPSRjaWAibYvWy0NCLCkYQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图 1｜静态数据与 RL 生成数据共享加权似然损失，右侧比较相同总算力下的表现

变化看似只是混合数据，实则改变了训练的**核心问题**。研究者不再只问下一阶段该用哪个算法，而是要决定此刻该学什么、占多大比例，以及何时调整。

## 二、关键一步，把 RL 写成最大似然

预训练、中期训练和监督微调本来就在做**最大似然**，难点是 **RL**。借助 **MaxRL**，把二元奖励下的更新理解为拟合当前策略在成功条件下的回答分布。

![表 1｜四类数据源在同一目标中的提示分布与目标分布](https://wechat2rss.bestblogs.dev/img-proxy/?k=a3d07292&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCUUxm3RCI8zPTJR7dWXSNOHf5eWs5CPjcKh0JxxbgcAHap0lOOr9ph2CMkwYk0oJx7F3Nlk5ic1RR1jUBoaWgllejFgP7a1YKo%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

表 1｜四类数据源在同一目标中的提示分布与目标分布

落到实现上，每个问题采样多个回答，正确回答按通过率的倒数加权，错误回答权重为零。它们随后与静态语料使用同一种逐 token 负对数似然损失。

![图 2｜生成器与训练器异步运行，共享数据缓冲区，并定期同步模型权重](https://wechat2rss.bestblogs.dev/img-proxy/?k=117ff300&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDKUevibias8PGHjZmsZ6amcl9nWYzIicNmtTIxVecib2leQlVL0DOslL1eZmGN3NT7pQJrPOyLSibkarKpC5ogseLd4qP46mOibOu8w%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图 2｜生成器与训练器异步运行，共享数据缓冲区，并定期同步模型权重

因此，**工程上**也不需要维护完全割裂的两套训练逻辑。提示 token 被屏蔽，语料、示范与 RL 回答仅权重不同，便能进入同一个训练器。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b8381947&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDxxVlWakOWMFm2OGGTJDPIfyaydtYxCB6N6H3boiawphNbRiayCtuNrG36Fq4jNvqBQXp6ufIWvssXNx3ZOsy7ibjwwVJ8CBqu4g%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

## 三、结果要放进总账里看

受控实验使用 **1.24**亿参数模型，固定 200 亿 token 预训练语料和 5.1 亿 token 中期训练语料，再让模型学习可验证的推理谜题。

![图 5｜横轴包含预训练、中期训练与 RL 的全部算力，上排为 pass@1，下排为 pass@16](https://wechat2rss.bestblogs.dev/img-proxy/?k=84e6ce4f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAaeibzkJB1NCjc3ewYZPaoA63Ll7kWRePDzaGIPxX9sAGjfFBSjpgUAIj8X8perXX8zTSrBjmiaxF4QTBqfJ55yTxz3BON76d6o%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图 5｜横轴包含预训练、中期训练与 RL 的全部算力，上排为 pass@1，下排为 pass@16

最佳统一配置在 Base、Extended 以及更大未见谜题上均超过分阶段基线。更值得注意的是，面对训练时未见的大谜题，几乎所有算力预算下的最佳准确率与覆盖率都来自统一配置。

优势并非均匀分布：分阶段训练在部分中等预算下仍更划算，统一训练的准确率优势主要出现在较高预算。比较训练方案时，模型最终分数和到达分数所消耗的算力必须一起计算。

## 四、真实数据带来的，是能力组合的变化

团队进一步用 7.6 亿参数模型进行数学 RL，同时混入 2.4 亿 token 的异构数据，覆盖网页、数学、代码与推理轨迹。

![图 7｜数据比例从 0 增至 5％ 后，数学、代码、语料损失与 SciQ 呈现不同变化](https://wechat2rss.bestblogs.dev/img-proxy/?k=aa9b4760&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCib5LstNu8YicQghTxnJRU2rtJSEvDu8Pv08lLDoJUgHGNaVAXKdumZlVjZNhYk9mJvsjWdv33mZwwhC9bQuyWUCstgkh39D650%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图 7｜数据比例从 0 增至 5％ 后，数学、代码、语料损失与 SciQ 呈现不同变化

非零混合比例都降低了留出语料损失，较大的比例还带来最高的数学覆盖率，SciQ 总体改善。与此同时，数学准确率仅有小幅下降，代码准确率却会受损，代码覆盖率则高于基座模型和分阶段训练。

所以统一训练并不是让所有指标同步上升。它提供的是一个可调节的能力组合，而混合比例与时间表正是新的控制旋钮。

## 五、收益还延续到下一次学习

数学训练结束后，所有模型再接受完全相同的代码 RL，不再加入中期训练数据。尽管部分统一模型起初代码准确率更低，最终却在 HumanEval＋ 和 MBPP＋ 上全部超过分阶段模型，其中 5％ 混合组在四项指标上均最佳。

![图 9｜统一训练形成的初始化，在后续 4000 次代码 RL 更新中展现更好的持续学习结果](https://wechat2rss.bestblogs.dev/img-proxy/?k=aa4ee40c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCUrJYicib03qwTtnlIvn92QaFL0C9Nx04T2HrCCEEwD6Ppqslibgdsiap07PCKyXfp6jjVAxDckFEhN2aE1QA3KRYwdwaicWjhskFE%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图 9｜统一训练形成的初始化，在后续 4000 次代码 RL 更新中展现更好的持续学习结果

这说明一种数据的价值不能只看当下分数，还要看它是否为后续学习留下更好的起点。

当前结论仍有清晰边界：实验规模较小，多数任务一次只优化一个 RL 目标，也尚未得到通用的混合配方或预测性缩放定律。下一步需要在更大模型、多任务和更长任务序列上联合研究数据调度与优化策略。

```
Training Foundation Models with a Single Algorithm  
https://arxiv.org/pdf/2610.40564  
https://github.com/yudasong/unified-training
```

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=29ab3389&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247513256%26idx%3D2%26sn%3D1c5281ffe748c0f328037881d56fe05a)
