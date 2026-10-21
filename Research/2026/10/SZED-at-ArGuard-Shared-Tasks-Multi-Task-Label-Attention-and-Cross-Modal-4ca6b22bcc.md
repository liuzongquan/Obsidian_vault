---
title: "SZED at ArGuard Shared Tasks: Multi-Task Label-Attention and Cross-Modal Fusion for Arabic Hateful Meme Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26972"
tags: ["仇恨模因", "多模态", "阿拉伯语"]
---

# SZED at ArGuard Shared Tasks: Multi-Task Label-Attention and Cross-Modal Fusion for Arabic Hateful Meme Detection

SZED融合MARBERTv2与CLIP做阿拉伯语仇恨模因二分类与多标签标注，A1 macro-F1为0.7597。

[阅读原文](https://arxiv.org/abs/2610.26972)

## 内容

arXiv:2610.26972v1 Announce Type: cross
Abstract: We present SZED's submission to ArGuard 2026 Track A: Arabic hateful meme detection. The task has two parts: binary classification (A1) and fine-grained multi-label tagging (A2). For A1, we fuse MARBERTv2 and CLIP ViT-L/14 embeddings, comparing concatenation, self-attention, and ensemble heads. For A2, we use a multi-task label-attention architecture with per-class query vectors and an auxiliary head for cascade calibration. We reach macro-F1 = 0.7597 on A1 and 0.3142 on A2 (averaged over 10 active classes). We report reproducibility across runs, per-class error patterns, and the effect of cascade calibration on the long-tailed A2 label space.
