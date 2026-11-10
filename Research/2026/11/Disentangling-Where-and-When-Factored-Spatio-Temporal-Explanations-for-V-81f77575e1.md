---
title: "Disentangling Where and When:Factored Spatio-Temporal Explanations for Video Action Recognition"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11214"
tags: ["视频动作识别", "时空解释", "扰动框架"]
---

# Disentangling Where and When:Factored Spatio-Temporal Explanations for Video Action Recognition

提出因子化扰动框架，分离视频动作识别的空间与时间解释，掩码稀疏约五倍。

[阅读原文](https://arxiv.org/abs/2611.11214)

## 内容

arXiv:2611.11214v1 Announce Type: cross
Abstract: Post-hoc explanation methods for video action recognition typically conflate spatial appearance and temporal dynamics into a single saliency or importance map. We propose a perturbation-based framework that disentangles these contributions into a spatial appearance mask ($M\_a$) and a temporal motion mask ($M\_m$). The two masks are jointly optimized against a frozen action recognition model through factored perturbation architecture, with nearest frame replacement to identify important temporal dynamics. A separation penalty discourages the appearance mask from spending budget on frames that the motion mask has already discarded. A ReLU-based area constraint penalizes explanations larger than an assigned budget. To evaluate these explanations, we introduce a separation protocol that sweeps spatial pixels and temporal frames independently, backed by proofs characterizing the proposed method. Across EPIC-Kitchens-55, EGTEA Gaze+, and Something-Something V2, our method attains the lowest deletion AUC against leading baselines while producing masks roughly five times sparser.
