---
title: "EgoJEPA: Beyond Retargeting for Dexterous Manipulation from Egocentric Videos"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 86
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20904"
tags: ["EgoJEPA", "灵巧操作", "JEPA"]
---

# EgoJEPA: Beyond Retargeting for Dexterous Manipulation from Egocentric Videos

提出EgoJEPA三阶段框架，从自我中心视频学习具身无关表示，跨三种机器人实现74%平均成功率。

[阅读原文](https://arxiv.org/abs/2610.20904)

## 内容

arXiv:2610.20904v1 Announce Type: cross
Abstract: Egocentric human videos offer a scalable alternative to costly robot demonstra- tions, yet transferring their manipulation priors to robot control remains chal- lenging. The commonly adopted retargeting-based approaches convert human wrist and finger poses into embodiment-specific action commands through hand- crafted geometric mappings. However, such mappings require meticulous recal- ibration across different embodiments and risk propagating hand-tracking errors into downstream robot control pipelines. To this end, we propose EgoJEPA, a three-stage framework that learns embodiment-agnostic representations from ego- centric human videos without rule-based human-to-robot retargeting: 1) Human- action pre-training learns effect-aware latent actions through JEPA-style visual prediction conditioned on hand-motion differences; 2) Latent-action-based world modeling jointly predicts future visual dynamics and latent actions, which decou- ples human prior pre-training from robot-specific control parameterizations; 3) Embodiment-specific tuning adapts the pretrained model to diverse robots through lightweight action adapters. Experiments on five real-world manipulation tasks across three robot embodiments demonstrate the effectiveness and efficiency of EgoJEPA. It achieves a 74% average success rate under the out-of-domain evalu- ation, compared with 65% for the retargeting baseline, while reducing cumulative cross-embodiment wall-clock cost by 47.2%, from 743.2 to 392.7 hours.
