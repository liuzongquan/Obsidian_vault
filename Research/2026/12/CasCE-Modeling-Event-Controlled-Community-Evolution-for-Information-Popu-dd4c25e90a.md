---
title: "CasCE: Modeling Event-Controlled Community Evolution for Information Popularity Prediction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03879"
tags: ["CasCE", "社区演化", "流行度预测"]
---

# CasCE: Modeling Event-Controlled Community Evolution for Information Popularity Prediction

提出CasCE事件控制社区演化框架，提升信息流行度预测。

[阅读原文](https://arxiv.org/abs/2612.03879)

## 内容

arXiv:2612.03879v1 Announce Type: cross
Abstract: Predicting information popularity from partial diffusion observations is a fundamental problem in information diffusion analysis. In real-world cascades, popularity emerges from the asynchronous growth of multiple user communities formed by shared interests or social ties. As propagation events occur, these communities exhibit heterogeneous activation and evolution patterns that collectively shape future cascade growth. However, existing methods primarily model node-level interactions or treat an entire cascade as a homogeneous diffusion process, overlooking the evolving dynamics of individual communities and their contributions to popularity prediction. To address this limitation, we propose CasCE, an event-controlled community evolution framework for information popularity prediction. CasCE explicitly models the temporal evolution of community states under the guidance of propagation events, where observed community growth over consecutive time intervals provides direct supervision for intermediate community representations. It further captures future cascade evolution by learning cascade-conditioned stable latent dynamics, enabling robust extrapolation beyond the observed diffusion. The forecasted dynamics are integrated with the observed cascade representation to estimate future popularity increments. Extensive experiments on Twitter, Weibo, and APS demonstrate that CasCE consistently outperforms state-of-the-art methods across all six evaluation settings, reducing MSLE and MAPE by up to 13.4% and 10.0%, respectively.
