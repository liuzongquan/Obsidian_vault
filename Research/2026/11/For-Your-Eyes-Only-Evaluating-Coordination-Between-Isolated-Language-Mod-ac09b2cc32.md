---
title: "For Your Eyes Only: Evaluating Coordination Between Isolated Language Model Instances"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.19504"
tags: ["模型协同", "隐写信号", "多实例协调"]
---

# For Your Eyes Only: Evaluating Coordination Between Isolated Language Model Instances

设计合作信号博弈，测试4个模型家族的7个模型在无共享记忆下于自然语言中传递可检测信号的能力，并发现可被用于误导。

[阅读原文](https://arxiv.org/abs/2609.19504)

## 内容

arXiv:2609.19504v2 Announce Type: replace-cross
Abstract: As model-generated content is increasingly consumed by other model instances in automated workflows, a practically important question arises: can a model embed a signal in natural language that an independent instance of the same model can detect, relying only on shared pre-training and task instructions, without any shared memory or coordination-specific training? We introduce For Your Eyes Only, a cooperative signalling game designed to evaluate this directly. A Sender produces free-form descriptions for two words, one of which is a hidden target; an isolated Receiver must identify it. We evaluate seven contemporary models from four model families on 300 word pairs from established psycholinguistic corpora, using the Double-Pass Success Rate to control for output biases. We find that most models struggle to maintain coordination once they are required to avoid detectable signals, while one frontier model retains near-perfect performance even after such filtering. We further show that models can direct this capability toward deliberate misdirection, and that coordination is consistently weaker across architectures than within them.
