---
title: "Confidence-Guided Pseudo-Label Refinement for Unsupervised Cross-Domain Person Re-Identification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25633"
tags: ["CGPLR", "行人重识别", "伪标签提纯"]
---

# Confidence-Guided Pseudo-Label Refinement for Unsupervised Cross-Domain Person Re-Identification

提出置信度引导伪标签提纯框架CGPLR，用三路选择性决策区分保留、重分配与延迟样本，Market→MSMT17达76.4% Rank-1。

[阅读原文](https://arxiv.org/abs/2610.25633)

## 内容

arXiv:2610.25633v1 Announce Type: new
Abstract: Unsupervised cross-domain person re-identification remains challenging because domain shifts generate noisy pseudo labels that are reinforced during iterative adaptation. Existing clustering-based methods often rely on limited reliability cues or global confidence criteria and may impose hard identity supervision on ambiguous target samples. To address these limitations, we propose CGPLR, a confidence-guided pseudo-label refinement framework for unsupervised domain-adaptive person re-identification. CGPLR estimates sample-level reliability by jointly modeling centroid compatibility, local neighborhood consistency, separation from the strongest competing cluster and temporal assignment stability. The resulting confidence distribution is used to derive cluster-adaptive upper and lower thresholds for a three-way selective decision. Reliable assignments are preserved, recoverable samples are reassigned only when an alternative cluster receives sufficient geometric and neighborhood support and highly ambiguous samples are deferred from hard identity supervision. The learning objective adapts to these decisions through confidence-weighted supervision for preserved samples, cautious corrected-label weighting for reassigned samples and label-free representation consistency for deferred samples. CGPLR achieves 76.4% Rank-1 accuracy and 47.6% mean average precision (mAP) on Market-1501 to MSMT17, and 95.1% Rank-1 accuracy and 87.7% mAP on MSMT17 to Market-1501, demonstrating effective reliability-aware selective adaptation. The code is available at https://github.com/Sundas058/CGPLR.
