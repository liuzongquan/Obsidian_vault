---
title: "Counting Symbols on Technical Drawings: A Benchmark and Verified Rewards for MLLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29309"
tags: ["CountDrawBench", "图纸计数", "代码验证RL"]
---

# Counting Symbols on Technical Drawings: A Benchmark and Verified Rewards for MLLMs

发布工程图纸计数基准CountDrawBench含1574题，并提出代码验证RL三种奖励，使Qwen3.5-9B准确率从49.3%升至54.3%。

[阅读原文](https://arxiv.org/abs/2611.29309)

## 内容

arXiv:2611.29309v1 Announce Type: cross
Abstract: Today's MLLMs can count objects in natural images. However, when asking them how many bolt holes appear in a mechanical drawing or how many nitrogen atoms are in a chemical structure, they often struggle. Counting in technical drawings remains challenging, as objects can be small, densely packed, or even implied by drawing conventions. To study this problem, we introduce CountDrawBench, a benchmark including floor plans, electrical schematics, mechanical drawings, and molecular structures, with 1,574 counting questions and instance-level annotations where available. Besides evaluation, we introduce Code-Verified RL, a reinforcement learning framework that teaches MLLMs to count with executable feedback. Our method combines three complementary rewards: a count reward that checks the final answer, an instance-matching reward that verifies object locations, and a zoom-based reward that checks counting consistency across local image regions. All three are integrated into a unified GRPO objective. Extensive experiments reveal that even leading MLLMs struggle on CountDrawBench, with the best evaluated model achieving only 59.3% accuracy. Our method improves Qwen3.5-9B from 49.3% to 54.3% accuracy, outperforming all evaluated open-source baselines. These results establish CountDrawBench as a challenging testbed for technical drawing understanding and demonstrate the value of code-verified rewards in these tasks. Code and data will be released upon acceptance.
