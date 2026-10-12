---
title: "AdaC-GRPO: Towards Mastering Long-Horizon Visual Sudoku Puzzles via Adaptive Curriculum Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13184"
tags: ["AdaC-GRPO", "视觉数独", "课程学习"]
---

# AdaC-GRPO: Towards Mastering Long-Horizon Visual Sudoku Puzzles via Adaptive Curriculum Learning

提出细粒度基准FG-Sudoku与自适应课程强化学习AdaC-GRPO，通过在线rollout准确率追踪最近发展区构建批次，使Qwen2.5-VL-7B逼近Gemini-2.5-Flash并弥合对Pro的62.2%差距。

[阅读原文](https://arxiv.org/abs/2610.13184)

## 内容

arXiv:2610.13184v1 Announce Type: new
Abstract: While reinforcement learning with verifiable reward (RLVR) enhances reasoning in large language models, its efficacy in long-horizon multimodal tasks remains underexplored. Visual Sudoku puzzles pose a representative challenge, requiring multi-step deductive reasoning over both local constraints and global dependency chains. To this end, we introduce FG-Sudoku, a fine-grained benchmark categorized by grid size and required deductive steps. Evaluations reveal that frontier MLLMs fail on complex long-range dependencies (e.g., 9\*9 puzzles). During post-training, this near-zero success rate causes severe reward sparsity, halting standard RLVR. We propose Adaptive Curriculum Group Relative Policy Optimization (AdaC-GRPO) to overcome this. Unlike rigid or prior-based schedules, AdaC-GRPO dynamically constructs training batches by tracking the model's "Zone of Proximal Development" via online rollout accuracy. Experiments demonstrate that AdaC-GRPO enables Qwen2.5-VL-7B to approach the performance of Gemini-2.5-Flash while bridging 62.2% of the overall accuracy gap to Gemini-2.5-Pro, with its generalizability further validated across InternVL-3.5 and Qwen3-VL.
