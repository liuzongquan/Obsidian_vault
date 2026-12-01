---
title: "EchoACE: Action-Centric Embodied Echocardiography Foundation Model"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38584"
tags: ["EchoACE", "超声心动图", "动作中心预训练"]
---

# EchoACE: Action-Centric Embodied Echocardiography Foundation Model

提出以物理位移排序为目标的动作中心表征学习，四项具身心动超声任务误差最多降46.2%。

[阅读原文](https://arxiv.org/abs/2611.38584)

## 内容

arXiv:2611.38584v1 Announce Type: new
Abstract: Embodied echocardiography, which aims to automate or assist with cardiac ultrasound scanning, requires multiple complementary capabilities: deciding probe movements, predicting their visual outcomes, inferring past probe motion, and evaluating scanning progress. All these capabilities share a common foundation in understanding the physical displacements, i.e., probe actions, between ultrasound views. However, existing foundation models are predominantly appearance-centric, organizing their latent spaces by visual similarity. In echocardiography, observations from the same probe pose can differ substantially due to cardiac motion, respiration, and imaging settings, while those from distant poses can appear similar. As a result, their latent spaces fail to preserve the physical proximity of ultrasound views. In this paper, we present EchoACE, a foundation model that moves beyond appearance-centric pretraining toward action-centric representation learning. The central idea is to reshape ultrasound representation geometry through a Physical Distance Ranking objective that encourages latent distances to preserve the ordering of physical displacements. Pretrained on over one million echocardiography samples, EchoACE provides a shared representation that consistently outperforms the strongest baseline across four embodied echocardiography tasks, reducing errors by up to 46.2\% and raising the correlation between latent and physical distances from 0.43 to 0.93. Remarkably, its action-centric pretraining stage reduces compute by 285$\times$ compared with the strongest baseline. Code will be released upon acceptance.
