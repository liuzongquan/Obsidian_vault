---
title: "scOPD: Routed On-Policy Self-Distillation for LLM-Based Single-Cell Annotation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31257"
tags: ["scOPD", "单细胞注释", "自蒸馏"]
---

# scOPD: Routed On-Policy Self-Distillation for LLM-Based Single-Cell Annotation

提出scOPD在线策略自蒸馏框架，对错误rollout引入成功同类的token级监督并在推理时成对精修，Qwen3-8B上细胞级准确率81.71%。

[阅读原文](https://arxiv.org/abs/2611.31257)

## 内容

arXiv:2611.31257v1 Announce Type: cross
Abstract: Motivation: Large language models (LLMs) have shown promise for single-cell annotation, but existing training methods mainly rely on scalar outcome rewards that provide limited supervision for intermediate biological reasoning. Batch-level annotation is particularly challenging because it requires jointly resolving local cell identities and a global one-to-one matching constraint, such that one local error can affect the entire assignment. Moreover, a single inference pass provides insufficient evidence for locating uncertain predictions. These limitations call for fine-grained reasoning supervision during training and uncertainty-aware refinement during inference.
Results: To address these challenges, we propose scOPD, an on-policy self-distillation framework for LLM-based single-cell annotation. After reasoning fine-tuning, scOPD adaptively routes qualified rollouts to reward-based optimization, while erroneous rollouts receive privileged token-level supervision from successful sibling trajectories. During inference, rollout disagreement triggers constraint-aware pairwise refinement of uncertain assignments. Across CellPuzzles and four out-of-domain disease datasets, scOPD consistently improves the performance of diverse LLM backbones, achieving average cell-level and batch-level accuracies of 81.71% and 44.49% with Qwen3-8B.
Availability and Implementation: Code and data are available at https://github.com/YuZhiyin/scOPD.
