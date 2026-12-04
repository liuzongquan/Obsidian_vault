---
title: "Video Representation and Temporal Modeling for Shoplifting Detection in Retail Environments"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05594"
tags: ["商店盗窃检测", "视频基础模型", "时序评分"]
---

# Video Representation and Temporal Modeling for Shoplifting Detection in Retail Environments

系统比较姿态与全帧视频管线及六种时序评分器，用于零售盗窃检测。

[阅读原文](https://arxiv.org/abs/2612.05594)

## 内容

arXiv:2612.05594v1 Announce Type: new
Abstract: Shoplifting is a persistent retail-security problem that causes financial losses and increases the monitoring burden on store personnel. Automatic shoplifting detection remains challenging because the relevant evidence is brief, heterogeneous, and often confined to small hand-object interactions that are partially occluded in retail CCTV footage. This paper presents a system-level study of the representations and temporal models used for this task. We first compare a privacy-oriented, pose-only pipeline with a full-frame video pipeline that couples video foundation models with temporal anomaly scorers. We then investigate the effects of representation and temporal modeling by comparing two modern video foundation models and six scoring architectures. We validate our study on three heterogeneous shoplifting datasets and evaluate both frame-level discrimination and video-level behavior. We observe that full-frame video representations outperform the evaluated pose baseline on a specific dataset, which may be attributed to body occlusion and pose-estimation errors. Across our experiments, different video foundation models exhibit a sensitivity-selectivity trade-off. The scorer architecture comparison shows that the downstream scoring architecture materially affects system performance. We conclude with practical implications for retail-security deployment and responsible human review.
