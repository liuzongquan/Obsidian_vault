---
title: "Label Smoothing in Disguise? Gated Knowledge Distillation for Low-Resource Bangla Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01065"
tags: ["知识蒸馏", "标签平滑", "孟加拉语"]
---

# Label Smoothing in Disguise? Gated Knowledge Distillation for Low-Resource Bangla Generation

测试门控知识蒸馏在六项孟加拉语任务，未显著优于普通KD，主要收益来自正则化。

[阅读原文](https://arxiv.org/abs/2611.01065)

## 内容

arXiv:2611.01065v1 Announce Type: cross
Abstract: Gated knowledge distillation (KD) weights teacher signals per token or example, aiming to trust an imperfect teacher only where it seems reliable. We test two gates: EWAD (entropy-weighted agreement-aware distillation), which gates tokens by teacher confidence, and CHAD (counterfactual harm-aware distillation), which gates examples by gradient alignment with validation data. Across six Bangla-centric tasks, three student models (60M to about 2B parameters), and two teacher families, no gate significantly improves plain KD in 45 comparisons. KD also fails to beat cross-entropy (CE) fine-tuning on gold outputs in 40 single-seed comparisons or three-seed runs on four tasks; CE leads on every summarisation metric. The main benefit of KD is regularisation: over ten fixed epochs, CE students lose 0.030 to 0.044 token-F1 from their early-stopped checkpoint, versus 0.005 to 0.025 for distilled students. Teacher-free label smoothing closes most of this gap. In one comparison, a teacher 0.29 token-F1 worse yields students at most 0.009 worse. Thus, gating may change regularisation strength but has little teacher knowledge to select. Findings are limited to Bangla-centric tasks and small students. We will release code, data splits, predictions, and scores.
