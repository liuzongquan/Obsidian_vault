---
title: "Reinforcement Learning for Neural Model Editing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.13461"
tags: ["模型编辑", "强化学习", "遗忘集"]
---

# Reinforcement Learning for Neural Model Editing

将神经模型编辑建模为强化学习问题，在遗忘任务中将遗忘集准确率降至0%并保持90%以上保留集精度。

[阅读原文](https://arxiv.org/abs/2606.13461)

## 内容

arXiv:2606.13461v2 Announce Type: replace-cross
Abstract: Editing pretrained neural networks requires specialized algorithms tailored to specific objectives. Designing such algorithms is often time-consuming and demands significant effort. We present an exploratory framework that formulates neural model editing as a reinforcement learning problem, where agents modify models using only reward feedback. We introduce two environments: MaskWorld, where agents scale weights multiplicatively, and ShiftWorld, where agents apply additive weight updates. The reward function combines a utility-preservation objective with a task-specific editing objective, enabling agents to learn targeted modifications while maintaining overall model performance. We evaluate the framework on bias mitigation in text classification and machine unlearning in image classification, both of which traditionally rely on specialized algorithms. Our results show that the learned edits reduce forget set accuracy to 0% while preserving over 90% retain set accuracy in the unlearning setting. In the bias mitigation setting, the learned edits improve performance on an unbiased evaluation dataset by more than 7% while maintaining general classification utility. These findings suggest that reinforcement learning can serve as a general framework for learning neural model editing policies from reward feedback.
