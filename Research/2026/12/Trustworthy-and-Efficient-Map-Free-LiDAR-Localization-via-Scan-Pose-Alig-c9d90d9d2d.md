---
title: "Trustworthy and Efficient Map-Free LiDAR Localization via Scan-Pose Alignment and Flow-Matching"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05240"
tags: ["LiDAR重定位", "SPAR", "流匹配"]
---

# Trustworthy and Efficient Map-Free LiDAR Localization via Scan-Pose Alignment and Flow-Matching

提出SPAR置信度估计与VeLoc流匹配位姿回归，实现地图无关LiDAR重定位及失败检测。

[阅读原文](https://arxiv.org/abs/2612.05240)

## 内容

arXiv:2612.05240v1 Announce Type: new
Abstract: Reliable map-free LiDAR relocalization requires not only accurate and efficient pose estimation but also trustworthy confidence estimation for detecting localization failures. However, estimating reliability to ensure trustworthy LiDAR relocalization remains largely unexplored. Also, existing LiDAR pose regression methods suffer from accuracy and efficiency trade-off. To address these limitations, we propose \textbf{SPAR } for confidence estimation and \textbf{VeLoc} for efficient pose regression. \textbf{SPAR} is a localization-method agnostic confidence estimator that reformulates localization reliability as scan-pose alignment. Given a query scan and a predicted pose, SPAR measures their compatibility in a learned embedding space and explicitly optimizes confidence scores to correlate scan with pose. \textbf{VeLoc} is proposed as an efficient and accurate pose regressor based on flow-matching for efficient pose refinement. Experiments on the Oxford and NCLT datasets demonstrate that the proposed framework achieves a favorable balance between efficiency and accuracy for LiDAR relocalization while enabling reliable localization failure detection across different localization backbones. The code is available at https://github.com/HaozeChang/VeLoc-SPAR
