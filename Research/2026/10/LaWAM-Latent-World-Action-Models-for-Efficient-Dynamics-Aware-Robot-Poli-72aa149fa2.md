---
title: "LaWAM: Latent World Action Models for Efficient Dynamics-Aware Robot Policies"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 86
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.15768"
tags: ["LaWAM", "世界动作模型", "机器人策略"]
---

# LaWAM: Latent World Action Models for Efficient Dynamics-Aware Robot Policies

提出LaWAM以潜在视觉子目标替代未来视频生成，LIBERO成功率98.6%，推理延迟低24倍。

[阅读原文](https://arxiv.org/abs/2606.15768)

## 内容

arXiv:2606.15768v2 Announce Type: cross
Abstract: Vision-Language-Action models (VLAs) leverage large-scale vision-language pretraining for semantic robot control, but often lack explicit foresight into how robot actions change the scene. World-Action Models (WAMs) address this limitation by conditioning policies on predicted futures, yet existing approaches typically rely on computationally expensive video generation with substantial pixel-level redundancy. We present LaWAM, a Latent World Action Model that exposes predictive dynamics to robot policies through compact latent visual subgoals instead of reconstructed future video. At the core of LaWAM is a latent-action-conditioned Latent World Model (LaWM). We obtain LaWM by training a latent action model in the latent space of a pretrained vision foundation model and repurposing its forward decoder to predict future observation features for scene evolution. LaWAM then conditions action generation on these predicted latent visual subgoals to enable dynamics-aware robot control. LaWAM achieves state-of-the-art or competitive success rates (SRs) across LIBERO (98.6% SR), RoboTwin (91.22% SR), and real-world manipulation tasks while retaining low-latency inference. LaWAM runs in 187 ms per action-chunk prediction and achieves up to 24x lower wall-clock latency than pixel-space WAMs.
