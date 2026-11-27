---
title: "NOLLI: A Difficulty-Calibrated English-Korean Puzzle Benchmark"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.04397"
tags: ["NOLLI", "英韩谜题", "难度校准"]
---

# NOLLI: A Difficulty-Calibrated English-Korean Puzzle Benchmark

发布程序生成英韩谜题基准NOLLI，含15类25任务7500题并按参考模型校准难度。

[阅读原文](https://arxiv.org/abs/2608.04397)

## 内容

arXiv:2608.04397v2 Announce Type: replace
Abstract: We introduce NOLLI, a procedurally generated, difficulty-calibrated English-Korean puzzle benchmark with 15 puzzle types (25 tasks; 7,500 items). Each instance is seed-regenerable, has a verified unique solution, and is scored deterministically. We calibrate difficulty behaviorally by tuning generator parameters to target accuracy bands on a reference model. NOLLI has three task families: matched direct translations, script adaptations over Hangul jamo (sub-syllabic letters), and Korean-only cultural or orthographic tasks. We evaluate 15 frontier, open-weight, and Korean-developed models; gap analyses use the 12 above a 3% overall-accuracy floor. On matched direct translations, English and Korean accuracy is equivalent within a prespecified $\pm 10$ percentage-point margin. Script adaptations behave differently: Korean Cipher trails English by up to 68.7 percentage points, while Cryptarithmetic over the same jamo shows no systematic Korean penalty, and Jamo Composition strongly correlates with Korean Cipher performance. Korean-only tasks are also heterogeneous: rule-application performance varies across models, while Kinship remains below each non-floor model's Korean direct-task baseline. Finally, structural size does not increase from Easy to Hard in 7 of 15 types, showing that size alone is an unreliable proxy for empirical difficulty.
