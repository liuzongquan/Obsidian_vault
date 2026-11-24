---
title: "Beyond a Single Crop: In-Context Adaptation for Player Re-Identification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.13259"
tags: ["ContextReID", "球员重识别", "上下文适应"]
---

# Beyond a Single Crop: In-Context Adaptation for Player Re-Identification

利用同帧其他球员与跨帧观测做视觉上下文适应，无需参数更新提升体育场景球员重识别。

[阅读原文](https://arxiv.org/abs/2610.13259)

## 内容

arXiv:2610.13259v2 Announce Type: replace
Abstract: Person re-identification is typically addressed by learning identity-discriminative embeddings from individual person crops. However, player re-identification in broadcast sports videos presents a unique challenge: players from the same team often share similar appearances. Conventional methods encode each player crop independently, overlooking the surrounding players and repeated observations that could help resolve these ambiguities. Here, we propose ContextReID, a framework for visual in-context adaptation that represents a player by jointly considering other players in the same frame and observations from different frames of the broadcast sequence. We implement this framework with a vision-language backbone trained with contrastive objectives for player retrieval and identity matching across the supplied context. Without requiring parameter updates or context identity labels at inference, the trained model adapts the target embedding to the supplied visual context. Experiments on SportsMOT, DanceTrack, and SoccerNet-GSR demonstrate superior retrieval performance compared with single-crop baselines. Cross-sport transfer experiments within SportsMOT further show that in-context adaptation can improve retrieval on sports excluded from training. These results highlight the empirical value of our method in utilizing spatial and temporal context without requiring identity labels or cross-frame identity associations at inference.
