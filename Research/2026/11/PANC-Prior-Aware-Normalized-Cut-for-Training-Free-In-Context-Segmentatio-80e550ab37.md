---
title: "PANC: Prior-Aware Normalized Cut for Training-Free In-Context Segmentation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.06912"
tags: ["PANC", "Normalized Cut", "上下文分割"]
---

# PANC: Prior-Aware Normalized Cut for Training-Free In-Context Segmentation

提出PANC在冻结ViT亲和图上注入带标注锚点，软性偏置归一化割特征空间，实现免训练上下文分割。

[阅读原文](https://arxiv.org/abs/2602.06912)

## 内容

arXiv:2602.06912v3 Announce Type: replace-cross
Abstract: We study training-free in-context segmentation with externally annotated context priors: given a target image and a small set of foreground/background tokens extracted from annotated context images, the goal is to segment the corresponding target concept without training, fine-tuning, or target-image clicks. Existing ViT-token spectral methods such as TokenCut are class-agnostic and can select the wrong object in multi-object scenes, or become unstable in low-semantic texture-dominated domains. We propose PANC, a prior-aware spectral segmentation pipeline that injects external labeled tokens into a frozen ViT affinity graph through two foreground/background anchor nodes. The anchors do not clamp target-image tokens; instead, they softly bias the Normalized Cut eigenspace while preserving the target-image affinity structure. PANC further uses prior-aware sign stabilization and prior-driven thresholding to obtain deterministic masks. Across heterogeneous saliency datasets and homogeneous low-semantic domains, PANC improves over architecture-matched no-prior token-graph baselines, with the largest gains in settings where class-agnostic saliency is ambiguous or weak.
