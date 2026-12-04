---
title: "CaliPath: Causally Calibrated Shared and Routed Pathways for Continual Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05589"
tags: ["CaliPath", "持续学习", "因果校准"]
---

# CaliPath: Causally Calibrated Shared and Routed Pathways for Continual Learning

提出CaliPath因果校准共享与路由路径，在七类持续流中保持无重放准确率并领先11点。

[阅读原文](https://arxiv.org/abs/2612.05589)

## 内容

arXiv:2612.05589v1 Announce Type: new
Abstract: Continual visual recognition must accommodate domain shifts and recurring class groups while retaining knowledge across heterogeneous feature spaces. We propose CaliPath (Causally Calibrated Shared and Routed Pathways), which integrates frozen statistical memory, a continually updated shared pathway, low-rank banks, and local experts. Its causal invariant knowledge calibration (CIKC) enforces consistency of class-discriminative coordinates under background swaps, then projects paired-intervention second moments off the span of background-randomized class means to calibrate covariances and align a classifier using synthetic features. We establish zero covariance inflation and Fisher-ratio preservation within the protected subspace, and enable exact statistical classifier evaluation through Woodbury identities. At inference, the frozen reference supplies bank probability masses for normalized, reliability-dependent memory fusion. Local experts refine within-group conditionals while exactly preserving fused group marginals under disjoint class ownership. With a small labeled calibration memory that only selects and scales the readout, CaliPath produces globally normalized predictions for individual images without replaying images in training or requiring task, domain, or group identifiers. With all baselines rerun under the same strict per-query protocol, CaliPath achieves the highest accuracy across seven continual streams, leads the 790-class seven-domain sequence by 11 percentage points, and surpasses the best baseline's worst-group accuracy on background-confounded CUB by 17 percentage points.
