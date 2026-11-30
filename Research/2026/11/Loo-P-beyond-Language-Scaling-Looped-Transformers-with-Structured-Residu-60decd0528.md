---
title: "Loo-P beyond Language: Scaling Looped Transformers with Structured Residuals"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36567"
tags: ["Loo-P", "循环Transformer", "结构化残差"]
---

# Loo-P beyond Language: Scaling Looped Transformers with Structured Residuals

Loo-P用结构化残差与超参迁移训练循环Transformer，在语言和多种视觉生成任务分析参数共享效果。

[阅读原文](https://arxiv.org/abs/2611.36567)

## 内容

arXiv:2611.36567v1 Announce Type: new
Abstract: Looped Transformers trade independent parameters for repeated computation, yet effective training, scaling, and performance at matched compute remain open questions. We introduce Loo-P, a pretraining recipe that combines structured residuals with hyperparameter transfer. Normalized module-wise and visit-wise coefficients allocate computation across attention, feed-forward modules, and recurrent visits, while coordinated residual and optimizer scaling support transfer across recurrence counts and unique depths. Selected on small task-specific proxies, these coefficients add no learned parameters. In language pretraining, Loo-P achieves lower validation cross-entropy than prior looped baselines while retaining effective learning rates as recurrence and unique depth grow, separately or together. Beyond scalability, our evaluation across language pretraining, 3D reconstruction, class-to-image generation, and text-to-image generation reveals that the effectiveness of parameter sharing is task-dependent. Under each task's compute-matching protocol, sharing offers a more favorable parameter-performance trade-off in the studied vision tasks than in language pretraining, where Loo-P narrows but does not close the gap to independent layers. In 3D reconstruction, Loo-P improves both pose accuracy and novel-view quality with 34.6% fewer parameters at matched encoder compute. Image generative models retain comparable pretraining losses, and our text-to-image model surpasses a non-looped baseline on GenEval and DPG-Bench after fine-tuning with 45% fewer parameters at matched compute. This contrast motivates the hypothesis that sharing is particularly effective when successive stages can reuse a common refinement operation, whereas other tasks benefit more from distinct transformations. Our results connect scalable training with where repeated computation can substitute for independent parameters.
