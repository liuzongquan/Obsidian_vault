---
title: "Language model capabilities fail in a shared, predictable order under compression and perturbation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11695"
tags: ["能力脆弱性", "压缩扰动", "预测顺序"]
---

# Language model capabilities fail in a shared, predictable order under compression and perturbation

对8个指令微调模型施加7种压缩扰动，发现短答案能力以中位相关0.90的固定顺序失效，且可用于预测量化剪枝损失。

[阅读原文](https://arxiv.org/abs/2611.11695)

## 内容

arXiv:2611.11695v1 Announce Type: cross
Abstract: Compression can preserve a language model's average accuracy while selectively degrading individual capabilities. Whether these losses follow method-specific patterns or a transferable order is unclear. We applied seven perturbation and compression methods to eight instruction-tuned models, scoring 16 tasks in four answer formats against preregistered predictions. Short-answer capabilities failed in nearly the same order under four random perturbations with different mechanisms (median correlation 0.90) and, within each model, under pruning and quantization (0.875). Intact answer margin, answer frequency and answer format predicted this order. Fragility profiles measured under random perturbation predicted which tasks and facts compression removes first and, after four-task calibration, held-out task accuracy (median absolute error 0.11-0.12, against 0.20-0.21 for uniform decline); profiles borrowed from other model families did almost as well. The order did not transfer across models under GPTQ quantization or hold for long-form tasks. Within short answers, what compression removes is predictable before deployment.
