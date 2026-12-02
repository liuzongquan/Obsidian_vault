---
title: "Ranking Infrared-Visible Fusion the Way Humans Do: A Learned Pairwise Preference Measure"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.01301"
tags: ["LPIFM", "红外可见光融合", "人类偏好评估"]
---

# Ranking Infrared-Visible Fusion the Way Humans Do: A Learned Pairwise Preference Measure

提出基于密集人类A/B/Tie比较训练的融合评估器LPIFM，与人类判断一致率79.1-84.0%，显著优于19种传统指标。

[阅读原文](https://arxiv.org/abs/2608.01301)

## 内容

arXiv:2608.01301v5 Announce Type: replace-cross
Abstract: Human pairwise comparison provides a direct basis for perceptual infrared-visible image fusion assessment, but dense annotation becomes costly as method pools grow. We present the Learned Perceptual Image Fusion Measure (LPIFM), among the earliest learned fusion assessors trained directly on dense human A/B/Tie comparisons. Given both source images, LPIFM compares two fused candidates using a shared hierarchical encoder and tie-aware objective, then ranks methods from predicted A/B/Tie decisions via Bradley-Terry modeling. Blinded, randomized annotation and expert adjudication yielded all 6,300 unordered comparisons among 25 methods across 21 Visible and Infrared Image Fusion Benchmark (VIFB) scenes. Across four VIFB evaluation settings, LPIFM achieves 79.1-84.0% agreement with human pairwise judgments and Spearman correlations of 0.937-0.977 with human-derived method rankings. On full method pools, accuracy exceeds the strongest of 19 conventional metrics by 16.1-21.0 pp. Consistency diagnostics show 100% candidate-swap agreement (zero hard swap violations) and no observed decisive preference cycles. External experiments on EVAFusion further demonstrate rapid adaptation to a different fusion-evaluation preference protocol. After only three epochs of fine-tuning, LPIFM surpasses all 19 conventional metrics in accuracy, macro-F1, and ranking correlation. The corpus, weights, and evaluation pipeline are publicly released as an open baseline for scalable, human-aligned fusion assessment.
