---
title: "KeepLoRA++: Continual Learning with Layer-Scaled Residual Gradient Adaptation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.16256"
tags: ["KeepLoRA++", "持续学习", "残差梯度"]
---

# KeepLoRA++: Continual Learning with Layer-Scaled Residual Gradient Adaptation

提出层缩放残差梯度适配方法KeepLoRA++，在持续学习中平衡预训练知识保留、旧任务保持与新任务可塑性。

[阅读原文](https://arxiv.org/abs/2606.16256)

## 内容

arXiv:2606.16256v2 Announce Type: replace
Abstract: Continual learning for pre-trained vision-language models requires balancing three competing objectives: retaining pre-trained knowledge, preserving knowledge from a sequence of learned tasks, and maintaining the plasticity to acquire new knowledge. In this paper, we study continual learning across Transformer layers and within each layer's parameter space, and propose an effective approach called KeepLoRA++. The inter-layer perspective examines how knowledge retention is distributed across layers, while the intra-layer perspective focuses on the parameter space within each layer. Our analysis reveals a structural property: general transferable knowledge is mainly encoded in the shallow layers and the principal subspace of the parameters, while task-specific adaptations are localized in the deep layers and the residual subspace. Motivated by this insight, KeepLoRA++ introduces a layer-scaled residual gradient adaptation method. Specifically, at the inter-layer level, we adopt a shallow-to-deep scaling strategy that assigns smaller update magnitudes to shallow layers and larger ones to deeper layers. At the intra-layer level, we constrain parameter updates to a gradient-informed residual subspace and simplify LoRA initialization without modifying the frozen backbone weights. We further derive an optimal allocation of update magnitudes across layers based on retention curvature and prove that the simplified initialization preserves the optimization trajectory. Extensive experiments demonstrate that KeepLoRA++ effectively balances these three objectives, achieving strong performance across image classification, visual question answering, and video understanding tasks. The implementation code is available at https://github.com/MaolinLuo/KeepLoRA.
