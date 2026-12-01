---
title: "Latent Advection Deficit: Detecting AI-Generated Videos via Energy-Normalized Motion-Compensated Residuals"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38043"
tags: ["LAD", "AI视频检测", "运动补偿"]
---

# Latent Advection Deficit: Detecting AI-Generated Videos via Energy-Normalized Motion-Compensated Residuals

提出潜空间平流亏空特征，用光流对齐潜表示残差检测AI生成视频，与流特征结合后ROC-AUC达83.04%。

[阅读原文](https://arxiv.org/abs/2611.38043)

## 内容

arXiv:2611.38043v1 Announce Type: new
Abstract: Generative video models nowadays can produce highly realistic videos, making reliable detection increasingly difficult when individual frames contain few visible artifacts. Temporal inconsistencies offer an additional source of forensic evidence but raw motion measurements can be influenced by scene dynamics and camera movement. This work introduces Latent Advection Deficit (LAD), an energy-normalized, motion-compensated feature for detecting AI-generated videos. LAD uses optical flow to warp the latent representation of one frame toward the next and measures the residual difference between the warped representation and the observed next-frame latent. Normalizing this residual by the total latent transition energy provides a relative measure of unexplained latent change. We evaluate LAD on a deduplicated corpus of 967 authentic and synthetic video clips from 498 source groups, covering multiple generative architectures. As a standalone feature, LAD achieves a ROC-AUC of 79.24%. When combined with flow-based descriptors, it achieves 83.04% ROC-AUC, an absolute improvement of 8.00 percentage points over the baseline model (75.04%), equivalent to a relative improvement of 10.66% (95% paired source-cluster bootstrap confidence interval for the absolute gain: [5.21, 10.87] percentage points). The combined model achieves 0.9588 ROC-AUC on the Open-Sora subset, although this result should be interpreted within the scope of that evaluation. Failure-mode analysis reveals substantially weaker discrimination in low-motion scenes, demonstrating that the feature is not equally informative across all video conditions. These findings suggest that motion-compensated latent residuals provide a useful complementary signal for video forensics. They also establish scene dynamics and temporal sampling as important considerations when assessing the reliability and generalizability of this approach.
