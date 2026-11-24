---
title: "GLiDE: A Fast, Calibrated Decision Model Distilled from Reasoning Teachers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26509"
tags: ["GLiDE", "决策模型", "单步推理"]
---

# GLiDE: A Fast, Calibrated Decision Model Distilled from Reasoning Teachers

GLiDE将推理教师蒸馏为单步决策模型，27B版本在HF Decision Index隐藏集得71.52居首。

[阅读原文](https://arxiv.org/abs/2611.26509)

## 内容

arXiv:2611.26509v2 Announce Type: replace
Abstract: Decision models score candidate answers in a single forward pass, but the intermediate reasoning that improves decision quality adds latency. We introduce GLiDE, a family of decision models from 0.4B to 27B parameters that distills reasoning into single-pass inference. Building on Qwen's hybrid architecture, GLiDE removes causal masking from full-attention layers so that context, question and candidate answers interact bidirectionally. It is trained with soft-target distillation from multiple teachers, including a reasoning model, and progressive post-training on diverse decision tasks. On the Hugging Face Decision Index, each of the five GLiDE models outscores every alternative of equal or smaller size. GLiDE V1.2 (27B) ranks first on edition 0.4.1 (22 October 2026) with a hidden-set score of 71.52, 2.0% calibration error and 92.9 ms median latency on one GPU, and shares first place on all three versions of the Artificial Analysis Decision Index. Both leaderboards are run by their maintainers on closed test sets. With checkpoint averaging and recurrent depth, GLiDE 27B reaches 73.37.
