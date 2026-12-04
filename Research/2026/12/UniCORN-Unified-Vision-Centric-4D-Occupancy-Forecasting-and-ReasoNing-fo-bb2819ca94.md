---
title: "UniCORN: Unified Vision-Centric 4D Occupancy Forecasting and ReasoNing for Autonomous Driving"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05416"
tags: ["UniCORN", "4D占据", "DriveReason-4D"]
---

# UniCORN: Unified Vision-Centric 4D Occupancy Forecasting and ReasoNing for Autonomous Driving

提出UniCORN在单一VLM中统一4D占据预测与场景推理，并发布含10万余未来导向问答的DriveReason-4D基准。

[阅读原文](https://arxiv.org/abs/2612.05416)

## 内容

arXiv:2612.05416v1 Announce Type: cross
Abstract: Understanding and reasoning about 3D environmental dynamics of diverse traffic scenes are both critical for safe navigation in autonomous driving. Existing priors can solely understand spatio temporal dynamics by a 4D occupancy forecaster, or ratiocinate 3D scenarios using a Vision-Language Model (VLM), with these two functionalities confined to separate systems. To bridge this divide, we propose UniCORN, a vision-centric framework that unifies 4D perception and reasoning within a consolidated VLM. By aligning 4D geometric representation and textual semantics into a shared latent space using a semantic-guided interaction module, UniCORN unifies the understanding and causal reasoning of 4D scene dynamics with a consolidated model. To support the training and standardized evaluation of future-oriented 4D reasoning, we introduce DriveReason-4D, the first largescale and temporally grounded 4D Visual Question Answering (VQA) benchmark for dynamic driving scenes. Given only historical multi-view observations, models are required to reason about future scene evolution. DriveReason-4D contains over 102K future-oriented QA pairs with human-verified Chain-of-Thought (CoT) rationales. Extensive experiments on nuScenes, OpenOccupancy, and DriveReason-4D demonstrate that UniCORN achieves competitive or better performance in both 4D occupancy forecasting and future-oriented scene reasoning.
