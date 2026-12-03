---
title: "Hand Trajectory Fusion for Egocentric Natural Language Query Grounding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.02962"
tags: ["Ego4D NLQ", "手部轨迹", "时序定位"]
---

# Hand Trajectory Fusion for Egocentric Natural Language Query Grounding

引入手部轨迹编码器并与视频文本特征融合，交互类查询R1@0.3提升2.54。

[阅读原文](https://arxiv.org/abs/2606.02962)

## 内容

arXiv:2606.02962v2 Announce Type: replace-cross
Abstract: Egocentric Natural Language Query (NLQ) grounding asks a model to localize, in a long first-person video, the temporal interval that answers a free-form text query. Existing methods fuse video appearance with the query but ignore hand motion, despite the fact that roughly 41% of Ego4D NLQ queries are answered at a moment of hand--object manipulation or their immediate outcomes. We propose a hand-trajectory encoder for converting a sequence of hand skeletons into highly-semantic hand kinematic features, which are then aligned and combined with pretrained video--text features through a cross-attention fusion strategy with adaptive gating. On the Ego4D NLQ v2 validation split, the clearest gains appear for Hand-Object Interaction queries (+2.54 R1@IoU=0.3) and Quantity/State queries (+4.32 R1@IoU=0.3), indicating that hand trajectory provides grounding cues beyond appearance alone.
