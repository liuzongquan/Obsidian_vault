---
title: "Learning to Plan by Looking Back: Hindsight Hierarchies for Training Reasoning Models"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 70
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12168"
tags: ["后见层级", "Lean证明", "自改进"]
---

# Learning to Plan by Looking Back: Hindsight Hierarchies for Training Reasoning Models

提出基于后见解的自改进循环训练推理模型，给出形式化规格与Lean实例，实验留待未来工作。

[阅读原文](https://arxiv.org/abs/2610.12168)

## 内容

arXiv:2610.12168v1 Announce Type: new
Abstract: We introduce a self-improvement loop for reasoning models based on the following observation: Even when the difficulty of a problem exceeds the model's current solving abilities, an additionally supplied solution might enable the model to extract useful solution ideas in hindsight. We operationalize this by jointly training the same model to exhibit the following three capabilities: predicting solution ideas from problems alone, reverse-engineering ideas from problems and known solutions, and solving problems using provided ideas. The loop alternates between reverse engineering such ideas from problems with supplied solutions and using these ideas as additional supervision for joint training of all three capabilities. We give a formal specification of our method and a concrete instantiation for interactive theorem proving in the Lean theorem prover; empirical evaluation remains future work.
