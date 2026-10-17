---
title: "Towards Continual Learning: Mitigating Forgetting With Subspace Tuning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22293"
tags: ["子空间微调", "灾难性遗忘", "持续学习"]
---

# Towards Continual Learning: Mitigating Forgetting With Subspace Tuning

SST把权重更新限制在次奇异子空间，保护最多99%子空间仍保持目标性能并将KL漂移降低2-4倍。

[阅读原文](https://arxiv.org/abs/2610.22293)

## 内容

arXiv:2610.22293v1 Announce Type: cross
Abstract: Large language models (LLMs) acquire new skills through fine-tuning, but it can destroy capabilities they already have: catastrophic forgetting remains a central obstacle to continual learning in LLMs. Recent works connect forgetting to how far, and along which directions, fine-tuning moves the weights. On-policy methods such as reinforcement learning and on-policy distillation avoid updating the principal singular directions of weight matrices and thus forget less. In contrast, SFT concentrates updates along these directions and is susceptible to catastrophic forgetting. In this work, we introduce Subspace Tuning (SST), which restricts each weight update to the bottom singular subspace, eliminating changes along the principal directions. SST is optimizer-agnostic and composes well with fine-tuning recipes including SFT and self-distillation. SST combines tight subspace protection, dense gradient estimation, and a simple refresh mechanism, enabling stronger learning than prior orthogonal fine-tuning methods. With these mechanisms, protecting as much as 99\% of the weight subspace substantially improves retention while preserving strong target-task performance. This behavior strengthens with model and data size and nearly eliminates forgetting in the large-model regime. SST also keeps the model close to its base distribution, inducing $2$--$4\times$ less KL drift than the baseline recipes. Overall, SST advances the learning--forgetting Pareto frontier, making it a practical default for fine-tuning pre-trained language models.
