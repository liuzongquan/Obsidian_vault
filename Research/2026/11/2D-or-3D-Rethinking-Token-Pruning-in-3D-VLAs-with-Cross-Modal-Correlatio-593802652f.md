---
title: "2D or 3D? Rethinking Token Pruning in 3D VLAs with Cross-Modal Correlation Awareness"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.09244"
tags: ["2Dor3D", "3D VLA", "Token剪枝"]
---

# 2D or 3D? Rethinking Token Pruning in 3D VLAs with Cross-Modal Correlation Awareness

提出2Dor3D，在固定预算下联合选择2D/3D token并利用跨模态相关性更新剪枝成本；RLBench/LIBERO加速1.86-2.10倍。

[阅读原文](https://arxiv.org/abs/2604.09244)

## 内容

arXiv:2604.09244v3 Announce Type: replace-cross
Abstract: 3D vision-language-action (VLA) models process both image and point cloud tokens at each control step, increasing the cost of action prediction. Token pruning can reduce this cost, but a token's contribution depends on which other tokens remain. We present 2Dor3D, a framework that jointly selects which 2D and 3D tokens to retain under a fixed token budget. Our analysis shows that either modality can compensate for the other within a patch, that neighboring correlations help explain differences in pruning risk, and that shared tokens couple pruning decisions across patches. In one box-closing observation, two patches with nearly identical interaction scores differed eightfold in the action deviation caused by removing their image token. Guided by these findings, 2Dor3D transfers cross-modal prediction residuals to retained tokens, uses neighborhood correlation entropy to explore more retention choices at local outliers, and updates pruning costs after each proposed exchange between coupled regions. A fused GPU kernel packs the selected tokens into a shorter sequence for subsequent Transformer layers. Across RLBench and LIBERO, 2Dor3D speeds up end-to-end inference by $2.06$--$2.10\times$ on MLA and $1.86$--$1.91\times$ on FiS-VLA, with task success rates 0.5--0.6 percentage points below the corresponding unpruned models.
