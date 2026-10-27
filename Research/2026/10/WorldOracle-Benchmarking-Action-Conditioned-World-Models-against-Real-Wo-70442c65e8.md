---
title: "WorldOracle: Benchmarking Action-Conditioned World Models against Real-World Executions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18826"
tags: ["WorldOracle", "动作条件世界模型", "真机对齐"]
---

# WorldOracle: Benchmarking Action-Conditioned World Models against Real-World Executions

提出WorldOracle基准，用配对真机执行结果从物理状态、空间对齐、关键区域与多视角一致性四维评估世界模型。

[阅读原文](https://arxiv.org/abs/2610.18826)

## 内容

arXiv:2610.18826v4 Announce Type: replace-cross
Abstract: We introduce WorldOracle, a benchmark specifically designed to evaluate action-conditioned world models (ACWMs) against paired real-world executions. Given the same initial observation and low-level action sequence, WorldOracle asks whether a predicted rollout reproduces what happens in the real world, including physical consequences and task-state transitions. We evaluate models along four complementary dimensions: physical state correctness, interaction spatial alignment, key interaction area fidelity, and multi-view action coherence. To support this evaluation, we curate real-world training and evaluation suites that cover different interaction dynamics and embodiments. The evaluation suite contains long, multi-segment episodes with both successful and failed executions, enabling evaluation across varied action outcomes and behavior distributions. Experiments on seven representative ACWMs reveal distinct model strengths and failure modes. WorldOracle provides a systematic foundation for measuring and advancing action-conditioned world modeling for manipulation. We release the datasets, evaluation code, and leaderboard: https://worldoracle-benchmark.github.io/.
