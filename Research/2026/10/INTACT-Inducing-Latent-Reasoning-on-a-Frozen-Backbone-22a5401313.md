---
title: "INTACT: Inducing Latent Reasoning on a Frozen Backbone"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19568"
tags: ["INTACT", "潜在推理", "冻结主干"]
---

# INTACT: Inducing Latent Reasoning on a Frozen Backbone

提出INTACT，用小外部编码器在冻结主干模型上诱导连续潜在推理前缀，经蒸馏与答案正确性强化训练，Llama-3.2-3B的GSM8K从75.8%升至79.3%并降低19%延迟。

[阅读原文](https://arxiv.org/abs/2610.19568)

## 内容

arXiv:2610.19568v1 Announce Type: new
Abstract: Latent reasoning replaces natural-language chains of thought with compact continuous "soft-token" representations, reducing the number of intermediate tokens that must be decoded autoregressively. We use a small external encoder to induce latent reasoning in a frozen backbone model. The encoder iteratively maps the backbone's hidden states to new latent blocks, constructing a latent reasoning prefix, after which the frozen model writes its remaining reasoning and its answer as text. Our method, INTACT, trains this encoder through distillation to reproduce the effect of written reasoning steps while keeping the model's behavior close to that of the frozen backbone, and then reinforces it on answer correctness. Across four frozen backbones from 1B to 8B, INTACT improves both GSM8K and average out-of-domain accuracy, including GSM8K gains from 75.8% to 79.3% on Llama-3.2-3B and from 77.6% to 79.7% on Qwen2.5-3B. It also reduces end-to-end latency per problem by 19% on Llama-3.2-3B and outperforms the evaluated latent-reasoning baselines at the 3B and 8B scales. Beyond the mathematics setting, the same recipe trained on a multi-domain corpus improves the frozen backbone on twelve evaluation benchmarks spanning mathematics, science, and commonsense, without task-specific adaptation.
