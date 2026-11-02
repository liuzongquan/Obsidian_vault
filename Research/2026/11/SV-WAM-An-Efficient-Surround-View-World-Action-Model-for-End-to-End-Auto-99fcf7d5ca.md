---
title: "SV-WAM: An Efficient Surround-View World-Action Model for End-to-End Autonomous Driving"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.03602"
tags: ["SV-WAM", "环视世界模型", "自动驾驶"]
---

# SV-WAM: An Efficient Surround-View World-Action Model for End-to-End Autonomous Driving

提出环视世界动作模型SV-WAM，用未来视频作训练监督并在部署丢弃视频分支，在NAVSIMv2和nuScenes领先。

[阅读原文](https://arxiv.org/abs/2609.03602)

## 内容

arXiv:2609.03602v2 Announce Type: replace
Abstract: World models (WMs) have demonstrated strong potential for end-to-end autonomous driving by learning predictive representations of future scene dynamics. However, generating future videos during inference introduces substantial computational overhead, leading many recent driving WMs to adopt a single front camera as input for efficient deployment. This design restricts spatial coverage in safety-critical maneuvers such as lane changes, merges, and turns. To address this limitation, we propose SV-WAM, a surround-view world-action model (WAM) that preserves full six-camera observations while maintaining efficient inference. SV-WAM leverages future-video prediction as dense training supervision for action learning within a shared generative model, rather than as an inference-time output. At the core of this design is an action-centered causal mask that prevents action tokens from attending to future-video tokens during joint action-video denoising. Consequently, the video branch can be discarded at deployment, enabling efficient action-only planning. Furthermore, we introduce a differentiable drivable-area compliance regularizer that penalizes vehicle-footprint corners approaching or crossing drivable boundaries, improving planning safety and boundary awareness. Extensive experiments on the closed-loop NAVSIMv2 benchmark and the open-loop nuScenes benchmark demonstrate that SV-WAM achieves state-of-the-art planning performance with low inference latency and competitive zero-shot transfer capability.
