---
title: "Learning How to Cube"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 86
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.16632"
tags: ["Cube-and-Conquer", "SAT求解", "4B模型"]
---

# Learning How to Cube

用MCTS数据与SFT+DPO训练4B模型学习立方启发式，SAT基准pass@5达53。

[阅读原文](https://arxiv.org/abs/2605.16632)

## 内容

arXiv:2605.16632v2 Announce Type: replace-cross
Abstract: Despite the effectiveness of Cube-and-Conquer (C&C) for solving challenging Boolean Satisfiability (SAT) problems, no prior work has shown that transformer-based models can learn effective cubing heuristics. We introduce a neuro-symbolic post-training framework for this task. We design an MCTS-based data curation pipeline that uses symbolic heuristics to explore splitting decisions over SAT competition formulas, producing preference data grounded in solver statistics and augmented with reasoning traces from a teacher model. Our two-stage post-training, supervised fine-tuning (SFT) followed by direct preference optimization (DPO), enables a 4B-parameter model to achieve a pass@5 score of 53 on 100 SAT competition benchmarks, surpassing frontier LLMs such as Claude-Sonnet-4 (50) and matching, with five attempts per benchmark, the best symbolic heuristic (53), which nonetheless remains preferable for a single attempt. Ablations show that SFT alone improves pass@5 from 46 to 51, with DPO adding 2 additional benchmarks; an entropy/agreement ablation on realized first-cube decisions further shows that SFT, not DPO, accounts for the root-level decision diversity that produces complementary per-run coverage over deterministic symbolic methods. This demonstrates that transformers can be trained to make effective cubing decisions in a domain traditionally dominated by symbolic methods.
