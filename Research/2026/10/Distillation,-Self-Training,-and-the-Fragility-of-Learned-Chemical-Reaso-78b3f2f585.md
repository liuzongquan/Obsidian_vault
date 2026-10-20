---
title: "Distillation, Self-Training, and the Fragility of Learned Chemical Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24199"
tags: ["化学推理", "蒸馏", "自训练"]
---

# Distillation, Self-Training, and the Fragility of Learned Chemical Reasoning

研究化学推理模型蒸馏与自训练，发现准确率提升不带来稳健推理，模型易在反驳下放弃正确答案。

[阅读原文](https://arxiv.org/abs/2610.24199)

## 内容

arXiv:2610.24199v1 Announce Type: new
Abstract: Automating synthesis planning for small-molecule drug design requires chemical reasoners that are accurate as well as open to inspection and adaptation, yet frontier language models remain unreliable at predicting reaction outcomes and difficult to deploy, while small open-weight models lack the necessary domain reasoning. We show that frontier supervision can serve as a one-time bootstrap for open models on forward reaction prediction. Our models, Resonance, distill an open-weight teacher's reasoning traces and then learn from their own verified outputs, turning a small base model with near-zero accuracy into a capable reaction predictor, while a stronger student surpasses its teacher through distillation alone. Accuracy, however, does not bring robust reasoning: the small student inherits its teacher's single-pass style, self-training mainly sharpens answers it could already reach, and it readily abandons correct answers under pushback, suggesting that chemical reasoning models should be evaluated on the robustness of their reasoning as well as on the accuracy of their answers.
