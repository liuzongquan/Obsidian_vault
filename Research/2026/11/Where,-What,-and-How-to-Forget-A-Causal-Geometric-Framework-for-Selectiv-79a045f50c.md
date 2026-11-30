---
title: "Where, What, and How to Forget: A Causal-Geometric Framework for Selective Capability Unlearning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35555"
tags: ["LOCUS", "能力遗忘", "子空间"]
---

# Where, What, and How to Forget: A Causal-Geometric Framework for Selective Capability Unlearning

提出LOCUS，用因果定位与正交子空间做能力遗忘，在保留通用效用上优于全局优化。

[阅读原文](https://arxiv.org/abs/2611.35555)

## 内容

arXiv:2611.35555v1 Announce Type: cross
Abstract: Capability unlearning in large language models faces a fundamental tension: removing a targeted capability deeply enough to resist recovery while preserving unrelated functionality. Existing methods largely treat unlearning as an optimization problem, modifying broad parameter regions without accounting for how capabilities are represented and executed. We instead formulate capability unlearning as a causal-geometric intervention problem, asking where a capability is causally mediated, what representational structure supports it, and how it can be selectively modified while limiting interference. We introduce LOCUS (Localized Orthogonal Capability Unlearning through Subspaces), a three-stage framework combining hierarchical bidirectional causal localization, contrastive capability-subspace estimation, utility-aware geometric projection, and localized utility-orthogonal hardening. We evaluate LOCUS on Qwen3-8B, Gemma-3-4B-IT, and Phi-4-mini-instruct across biological, cybersecurity, and chemical capabilities from WMDP alongside broad retained-utility benchmarks. Across model families, LOCUS achieves competitive forgetting while retaining substantially more general utility than global optimization baselines, with gains growing under stronger forgetting. Mechanistic analyses show that capability effects concentrate in a restricted set of components and are captured by low-dimensional representation structure, while cross-domain evaluations show limited interference with other hazardous capabilities. Recovery experiments further show that LOCUS consistently slows recovery under representation steering, target-domain relearning, and adversarial LoRA fine-tuning, though strong adaptation can partially restore the capability. Overall, exploiting causal support and representational geometry enables more selective, recovery-resistant unlearning than broad parameter optimization.
