---
title: "AI-Mediation in Retail Markets: Revenue Effects and Assortment Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12917"
tags: ["AI导购", "选品优化", "Plackett-Luce"]
---

# AI-Mediation in Retail Markets: Revenue Effects and Assortment Optimization

研究AI中介下的零售选品优化，构建AI模型排名数据集并拟合Plackett-Luce，发现忽略中介造成2.52%至11.37%收入损失，简单确定性插件损失不超0.53%。

[阅读原文](https://arxiv.org/abs/2610.12917)

## 内容

arXiv:2610.12917v1 Announce Type: new
Abstract: AI shopping assistants increasingly influence which products consumers consider. We study retail assortment planning under AI mediation, where a retailer chooses a catalog, an AI intermediary forms a customer-facing shortlist, and the customer chooses from that shortlist according to a multinomial logit model. We consider both deterministic mediation, in which the AI follows a fixed segment-specific ranking, and stochastic mediation based on the Plackett-Luce model.
Empirically, we construct a dataset of product rankings from leading AI models, estimate Plackett-Luce ranking models, and evaluate their predictive performance on held-out assortments. Combining these estimates with synthetic customer preferences, we find that accounting for AI mediation can materially change optimal assortments and revenue. Across the tested capacity configurations, ignoring mediation yields mean revenue losses between 2.52% and 11.37% relative to the PL optimum. A much simpler deterministic plug-in, based only on the ordering of fitted AI utilities, performs substantially better, with mean losses of at most 0.53%.
Motivated by this performance, we study assortment optimization under deterministic mediation. We characterize its computational complexity and show that, for any fixed number of customer segments, the problem admits a fully polynomial-time approximation scheme.
