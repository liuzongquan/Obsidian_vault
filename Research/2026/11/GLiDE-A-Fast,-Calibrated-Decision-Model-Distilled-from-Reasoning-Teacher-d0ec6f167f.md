---
title: "GLiDE: A Fast, Calibrated Decision Model Distilled from Reasoning Teachers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26509"
tags: ["GLiDE", "决策模型", "校准"]
---

# GLiDE: A Fast, Calibrated Decision Model Distilled from Reasoning Teachers

提出GLiDE决策模型系列，从推理教师蒸馏并去除因果掩码，27B模型达73.37分、ECE 2.1%、单GPU延迟92.9ms。

[阅读原文](https://arxiv.org/abs/2611.26509)

## 内容

arXiv:2611.26509v1 Announce Type: new
Abstract: Decision models enable fast, confidence-aware decisions by scoring candidate answers in a single forward pass, without generating text or intermediate reasoning. Yet reasoning can substantially improve decision quality, raising the question of whether its benefits can be retained without the cost of generating it. We investigate this question with \textbf{GLiDE}, a family of decision models spanning 0.4B to 27B parameters.
Building on Qwen hybrid language models, GLiDE enables bidirectional interactions between the context, question, and candidate answers by removing causal masking from full-attention layers. To transfer reasoning capabilities into single-pass inference, we combine soft-target distillation from multiple teachers, including a reasoning model, with progressive post-training on diverse decision tasks. We further explore parameter-free recurrent depth to increase inference-time computation without generating tokens.
Across five model sizes, GLiDE lies on the performance--parameter Pareto frontier of the Hugging Face \DI{}, with each model outperforming evaluated alternatives of equal or smaller size. \dmtwo{} (27B) achieves a hidden-set score of 71.52, with an expected calibration error of 2.0\% and a median latency of 92.9\,ms on a single GPU. Further checkpoint averaging and parameter-free recurrent depth yield GLiDE~27B, which reaches 73.37 with an expected calibration error of 2.1\%.
