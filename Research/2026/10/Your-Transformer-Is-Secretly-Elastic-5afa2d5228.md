---
title: "Your Transformer Is Secretly Elastic"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20588"
tags: ["弹性Transformer", "剪枝", "稀疏"]
---

# Your Transformer Is Secretly Elastic

提出免重训练方法将预训练Transformer弹性化为单一模型，在27个模型上支持至多60%稀疏，DINOv3剪枝50%仅降0.8%精度。

[阅读原文](https://arxiv.org/abs/2610.20588)

## 内容

arXiv:2610.20588v1 Announce Type: cross
Abstract: Scaling up transformers has produced models with broad capabilities, deployed across heterogeneous hardware and fluctuating workloads. Yet, model families offer only a few fixed sizes (e.g., S, B, L), forcing users to commit to a model based on hardware and latency constraints. This rigidity is often suboptimal under varying query loads. We introduce a retraining-free method that elastifies pre-trained transformers into a single model that adapts on-the-fly across a continuum of computational budgets. Our key contribution is a differentiable relaxation of the functional unit-ranking problem: unlike prior work, which optimizes a single importance weight per MLP block or attention head, we rank every individual MLP neuron and attention head jointly, on a common scale, by minimizing the model's loss under soft pruning across many sparsity targets, all at once. Across 27 vision and text transformer encoders ranging from 22M to 8B parameters, our method yields smooth degradation up to 60% sparsity and outperforms one-shot baselines under deep pruning. For example, pruning DINOv3 ViT-H+/16 to 50% sparsity removes 427M parameters while reducing ImageNet-1k linear-probing accuracy by only 0.8%, without the need for weight correction or retraining. At 60% sparsity, a pruned AugReg ViT-B/16 model achieves up to $1.80\times$ higher throughput and $1.26\times$ lower single-query latency on an A100 GPU. Elastic models are produced in minutes, with construction time scaling sub-linearly with parameter count.
