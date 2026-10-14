---
title: "Structural Chain-of-Thought: Reasoning with Executable Computational Graphs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15107"
tags: ["结构CoT", "计算图", "强化学习"]
---

# Structural Chain-of-Thought: Reasoning with Executable Computational Graphs

提出Structural Chain-of-Thought，让模型生成可执行计算图替代自由推理，图强化学习提升准确率并缩短生成长度5-6倍。

[阅读原文](https://arxiv.org/abs/2610.15107)

## 内容

arXiv:2610.15107v1 Announce Type: new
Abstract: Chain-of-thought prompting enables reasoning in large language models but produces explanations that are difficult to verify, expensive to generate, and not always faithful. We introduce a Structural Chain-of-Thought framework where models generate executable computational graphs instead of free-form reasoning. The final answer is obtained by deterministically executing the graph. The model is trained using graph-based reinforcement learning that rewards structural validity, answer correctness, and node overlap with reference graphs.
Experiments across five benchmarks and four model families show that our method consistently improves accuracy over supervised graph training and can reduce generation length by up to 5-6x compared with standard GRPO and chain-of-thought supervised training. Our faithfulness experiments reveal that models trained with our approach tend to rely on deriving their answers from the generated graphs rather than producing post-hoc rationalizations as usually in chain-of-thought reasoning.
