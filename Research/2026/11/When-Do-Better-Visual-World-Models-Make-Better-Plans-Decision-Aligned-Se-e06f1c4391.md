---
title: "When Do Better Visual World Models Make Better Plans? Decision-Aligned Selection for Latent Planning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28919"
tags: ["世界模型", "决策对齐", "DAS"]
---

# When Do Better Visual World Models Make Better Plans? Decision-Aligned Selection for Latent Planning

论文识别决策相关残差DRR，并提出DAS选择规则提升视觉世界模型规划中的候选排序质量。

[阅读原文](https://arxiv.org/abs/2611.28919)

## 内容

arXiv:2611.28919v1 Announce Type: new
Abstract: Visual world models enable goal-conditioned planning by predicting the outcomes of candidate actions in latent space. However, planning depends on how well a model ranks candidates, whereas training optimizes how accurately it predicts each one. We identify the Decision-Relevant Residual (DRR), the part of the cost error that can reorder candidates, and show that the more training reduces the DRR, the more it improves selection (Spearman $\rho = 0.82$, vs. $0.61$ for prediction error). Building on this insight, we introduce Decision-Aligned Selection (DAS), a plug-in selection rule that scores candidates by the standardized consensus of several independently trained checkpoints, which averages out their checkpoint-specific residuals. Across two model families (LeWorldModel and DINO-WM) and five tasks, DAS selects better actions than single checkpoints in 12 of 18 configurations and outperforms training one model three times longer in 14 of 18. In closed loop, DAS improves success over single checkpoints in 6 of 9 pre-registered LeWM comparisons.
