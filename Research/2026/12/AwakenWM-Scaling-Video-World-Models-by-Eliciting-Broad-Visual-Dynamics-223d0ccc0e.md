---
title: "AwakenWM: Scaling Video World Models by Eliciting Broad Visual Dynamics"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05175"
tags: ["AwakenWM", "视频世界模型", "B2P训练"]
---

# AwakenWM: Scaling Video World Models by Eliciting Broad Visual Dynamics

提出AwakenWM，用W-ADE与B2P训练扩展视频世界模型，仅780小时数据达WBench竞争性能，2.8倍数据效率。

[阅读原文](https://arxiv.org/abs/2612.05175)

## 内容

arXiv:2612.05175v1 Announce Type: new
Abstract: Video world models predict future video frames conditioned on current visual state and input actions. Many approaches adapt pretrained video models into interactive video world models by fine-tuning them on some carefully curated action-labeled videos. However, acquiring such data often requires costly scene construction, data collection, and annotation, limiting scene diversity and generalization to unseen new environments. To address this challenge, we propose AwakenWM, which combines the Broad-to-Precise (B2P) training framework with a World-Oriented Agentic Data Engine (W-ADE) to scale up video world model training by awakening and transferring the broad visual dynamics knowledge from general-purpose models. To exploit this knowledge for training, W-ADE uses coverage-guided exploration to identify underexplored combinations of scenes and intended actions, then directs general-purpose models to generate videos for them. Within B2P training, a Broad Dynamics Learning (BDL) stage first learns broad visual dynamics priors from these videos, and Precise Action Alignment (PAA) subsequently aligns these priors with input actions using limited precise action supervision. Experiments exhibit that scaling W-ADE-generated BDL data consistently improves continuous control in unseen scenes under fixed precise action supervision, establishing an effective scaling axis beyond costly action-labeled data. With only 780 hours of training videos, our AwakenWM achieves competitive performance on WBench, while delivering 2.8 times data efficiency of representative previous method SolarWM. Project page: https://wwwsy03.github.io/AwakenWM/.
