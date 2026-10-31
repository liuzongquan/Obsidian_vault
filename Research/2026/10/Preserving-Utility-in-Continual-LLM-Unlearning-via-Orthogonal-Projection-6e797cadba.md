---
title: "Preserving Utility in Continual LLM Unlearning via Orthogonal Projections"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.40483"
tags: ["持续遗忘", "正交投影", "COP"]
---

# Preserving Utility in Continual LLM Unlearning via Orthogonal Projections

提出持续正交投影COP，将每次遗忘更新限制在历史遗忘集激活子空间的正交补上，在TOFU与RWKU上保持效用且不削弱遗忘。

[阅读原文](https://arxiv.org/abs/2610.40483)

## 内容

arXiv:2610.40483v1 Announce Type: cross
Abstract: Unlearning concerns the task of removing the influence of a sensitive portion of the training data, such as protected, copyrighted or private text, from a model without retraining it from scratch. While unlearning requests happen continuously during a model's lifetime, the vast majority of LLM unlearning methods are ill-suited for iterated removal, yielding steep decay in forgetting and utility upon sequential unlearning. This decay stems from interference between successive updates, as each new deletion can undo earlier ones or push the model further along directions already degraded by them. To address this, we introduce Continual Orthogonal Projection (COP), a gradient-projection scheme that restricts each update to the orthogonal complement of activation subspaces cached from prior forget sets. This approach provably guarantees first-order non-interference with earlier deletions. COP stores only a low-rank basis per layer, requiring neither past gradients nor previous forget sets, and plugs into unlearning methods that update the model through gradient steps on a differentiable loss without modifying its objective. Experiments on standard LLM unlearning benchmarks (TOFU and RWKU) show that COP preserves utility across sequential requests without weakening forgetting, preventing the collapse of standard objectives and forgetting more effectively than continual-specific baselines.
