---
title: "Distilling LLM Feedback for Lean Theorem Proving"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.30861"
tags: ["Feedback Distillation", "Lean4", "定理证明"]
---

# Distilling LLM Feedback for Lean Theorem Proving

提出Feedback Distillation训练法，用特权反馈做token级自蒸馏，在Lean4定理证明中保持更高轨迹多样性且pass@k更好。

[阅读原文](https://arxiv.org/abs/2605.30861)

## 内容

arXiv:2605.30861v2 Announce Type: replace
Abstract: Post-training for reasoning models typically combines supervised fine-tuning with reinforcement learning from verifiable rewards, most commonly with GRPO. However, this algorithm suffers from sparse rewards, limited exploration, and mode collapse. Building upon recent works on self-distillation, we propose Feedback Distillation, a training method where the model is trained to match, at the token level, its own distribution conditioned on privileged feedback produced by a language model. Feedback Distillation offers token-level supervision and can inject external knowledge. Evaluating our method for Lean4 theorem-proving, we find that Feedback Distillation maintains greater diversity in generated trajectories than GRPO, yielding higher policy entropy and better pass@k scaling. The two methods are complementary: initializing GRPO from a Feedback Distillation checkpoint outperforms either method alone. All in all, our results suggest a promising avenue to improve post-training for complex reasoning.
