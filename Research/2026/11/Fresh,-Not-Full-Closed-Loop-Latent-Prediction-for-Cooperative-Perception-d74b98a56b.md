---
title: "Fresh, Not Full: Closed-Loop Latent Prediction for Cooperative Perception over Real C-V2X Links"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36561"
tags: ["Mirror-JEPA", "协同感知", "C-V2X"]
---

# Fresh, Not Full: Closed-Loop Latent Prediction for Cooperative Perception over Real C-V2X Links

Mirror-JEPA在C-V2X链路维护接收端特征镜像，只传变化单元并验证潜预测，显著降低通信并恢复精度。

[阅读原文](https://arxiv.org/abs/2611.36561)

## 内容

arXiv:2611.36561v1 Announce Type: new
Abstract: Cooperative perception enables vehicles to share intermediate features, but over real C-V2X links a full feature message can be nearly one second old by the time it is received and fused. On the CooperScene benchmark, this delay reduces the CoSDH detector's 3D AP@0.7 by 6.8 points. Selecting what to transmit by detection confidence, a common criterion in communication-efficient methods, recovers less than 5% of this loss. In contrast, transmitting only the feature cells that differ from the receiver's current state recovers approximately 80% of the loss while using just 6% of the bytes. Realizing this advantage requires the sender to know what the receiver currently holds. We address this challenge by maintaining an exact mirror of the receiver's feature state at each sender. For every cell, the sender determines whether the receiver should retain its existing feature, clear it, replace it with a latent prediction generated jointly by both ends, or receive an updated one. Crucially, a prediction is used only when the sender has verified its consistency with the current feature, at a cost of approximately one byte per cell compared with twelve bytes for a full feature. Under an equal-byte keyframe setting, the resulting protocol, Mirror-JEPA, outperforms a causal keyframe baseline on the held-out test set, improving BEV AP@0.7 by 2.2 points and 3D AP@0.5 by 4.0 points, while satisfying all criteria established before test evaluation. Compared with transmitting full feature messages every frame, Mirror-JEPA reduces communication by a factor of 4.5 and achieves higher scores on three of four test metrics. It also reduces false positives by 89% at locations previously occupied by vehicles.
