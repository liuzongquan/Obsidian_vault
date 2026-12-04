---
title: "MOTSR: Learning Multi-Order Temporal Dynamics with Spatial Residuals for Generalizable AI-Generated Video Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04851"
tags: ["AI视频检测", "多阶时序", "空间残差"]
---

# MOTSR: Learning Multi-Order Temporal Dynamics with Spatial Residuals for Generalizable AI-Generated Video Detection

MOTSR融合多阶时序差分与高通空间残差双分支，五个基准46种生成器上平均AP达98.34%。

[阅读原文](https://arxiv.org/abs/2612.04851)

## 内容

arXiv:2612.04851v1 Announce Type: new
Abstract: Recent advances in video generation have made AI-generated videos increasingly realistic, posing significant challenges to reliable authenticity verification. Although temporal dynamics provide valuable forensic cues, summarizing them with predefined statistics may discard discriminative structure in frame-level feature trajectories. Furthermore, temporal modeling alone may overlook spatial characteristics relevant to video authenticity. To address these limitations, we propose MOTSR, a dual-branch framework that learns multi-order temporal dynamics with spatial residuals for generalizable AI-generated video detection. Specifically, we derive first- and second-order differences from pretrained visual features and jointly encode them with the original frame representations to capture multi-order temporal patterns. In parallel, a lightweight convolutional branch learns fine-grained forensic representations from high-pass spatial residuals. Both branches are jointly optimized using fused and auxiliary classification objectives, while their video-level logits are averaged for final prediction. Extensive experiments on five benchmarks covering 46 generators demonstrate that MOTSR achieves a mean AP of 98.34\%, AUC of 98.38\%, and ACC of 89.73\%, consistently outperforming 18 representative baselines. Code and pretrained models will be released at https://github.com/hwang-cs-ime/MOTSR.
