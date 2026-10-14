---
title: "zkLLMPoT: Efficient Zero Knowledge Proof of Training for Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.08258"
tags: ["zkLLMPoT", "零知识证明", "训练审计"]
---

# zkLLMPoT: Efficient Zero Knowledge Proof of Training for Large Language Models

提出零知识框架zkLLMPoT通过前向评估证明检查点属性，13B模型覆盖算子证明耗时131秒、验证不足半秒。

[阅读原文](https://arxiv.org/abs/2610.08258)

## 内容

arXiv:2610.08258v2 Announce Type: replace
Abstract: Auditing the claimed outcomes of large language model (LLM) training is challenging when model weights and training data are private, while cryptographically proving the full training process is prohibitively expensive at Transformer scale. We present zkLLMPoT, a zero-knowledge framework that certifies auditor-defined properties of a trained checkpoint through forward evaluation rather than verification of its optimization trajectory. zkLLMPoT includes 2 phases: 1) The trainer fixes the architecture and the model weights are committed. Then the auditor selects challenge sequences, preventing the trainer from modifying the checkpoint in response to the audit data. 2) Then the trainer proves the objective value attained by the committed model on those sequences. This formulation makes the certification cost independent of the number of training iterations, without revealing model weights or requiring access to private training data. We build on sumcheck- and lookup-based arguments to certify Transformer computations, while supporting next-token loss and task-specific audit objectives. Across four model families, operator-level benchmarks yield proving times of 41-59 seconds for 1.1-1.5B-parameter models and 131 seconds at 13B for the covered operators, with verification below half a second at a sequence length of 512.
