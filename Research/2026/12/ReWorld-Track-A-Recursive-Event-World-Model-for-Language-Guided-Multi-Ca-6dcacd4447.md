---
title: "ReWorld-Track: A Recursive Event World Model for Language-Guided Multi-Camera Tracking"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.36677"
tags: ["ReWorld-Track", "多摄像头跟踪", "世界模型"]
---

# ReWorld-Track: A Recursive Event World Model for Language-Guided Multi-Camera Tracking

提出递归事件世界模型ReWorld-Track，将关联不确定性传入未来预测，在CityFlowV2和MTMMC上提升身份连续性与交接预测。

[阅读原文](https://arxiv.org/abs/2609.36677)

## 内容

arXiv:2609.36677v3 Announce Type: replace
Abstract: Language-guided multi-camera tracking must preserve a target identity across unobserved gaps, where similar candidates and uncertain returns can make early associations unreliable. A wrong match can corrupt the history used to predict later observations and propagate identity errors across subsequent camera handoffs. We propose ReWorld-Track, a recursive event world model that carries association uncertainty into future predictions. Candidate matches and continued waiting define alternative target states, whose posterior probabilities are used to update a persistent recurrent belief. This representation preserves uncertainty about alternative trajectories through successive observations. This belief predicts the next camera, arrival time, and entry region, while appearance and language evidence guide association. By training across successive handoffs, the model learns to retain uncertainty that remains useful for later predictions and identity decisions. ReWorld-Track achieves HOTA scores of 65.19 on CityFlowV2 and 45.36 on MTMMC, with improved identity continuity across repeated handoffs. On MTMMC, its structured posterior update gains 0.50 HOTA points over a similarly sized generic updater and 0.94 points over fixed-moment soft association, raising next-camera accuracy from 86.03% to 87.41% and reducing median arrival-time error from 0.78 s to 0.71 s for subsequent target returns.
