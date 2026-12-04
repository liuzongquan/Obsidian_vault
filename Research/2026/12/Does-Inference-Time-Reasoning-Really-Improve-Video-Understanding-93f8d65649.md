---
title: "Does Inference-Time Reasoning Really Improve Video Understanding?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04859"
tags: ["TGVMME", "视频理解", "时间定位"]
---

# Does Inference-Time Reasoning Really Improve Video Understanding?

发现视频基准存在12-41%捷径题，提出TGVMME要求答案与时间定位，推理增益集中于捷径题。

[阅读原文](https://arxiv.org/abs/2612.04859)

## 内容

arXiv:2612.04859v1 Announce Type: cross
Abstract: Video understanding models achieve impressive accuracy on recent benchmarks, but do these benchmarks truly measure genuine grounded understanding? We systematically investigate this question by controlling frame sampling density across VideoMME, Video-MMMU, and LVBench, pairing thinking and no-thinking modes on identical sampled frames. Our analysis identifies shortcuts in 33.33%, 41.00%, and 12.46% of questions, respectively, through world knowledge, answer-choice structure, or frame-level cues that allow models to answer correctly without engaging temporal visual evidence. Requiring temporal grounding---both correct answers and temporal localization---exposes a wide gap between answering questions and locating supporting evidence. To address these limitations, we introduce TGVMME, a temporally grounded benchmark with 1,500 questions requiring both answer correctness and temporal localization. Using TGVMME to analyze reasoning models, we find that inference-time reasoning yields small or mixed changes under sparse sampling and grows with frame sampling density across evaluated model families. On existing benchmarks, reasoning gains concentrate on detected shortcut questions in aggregate: +3.99 percentage points compared with -2.84 points on the remaining questions, a +6.83-point paired contrast with a 95% confidence interval of [+5.68, +7.98]. Finally, for Qwen3-VL on TGVMME, raising frame sampling density from 0.2 to 1 frame per second yields +19.84 answer-accuracy points, compared with +1.44 points from enabling reasoning at 1 frame per second, demonstrating the value of frame-efficient architectures and grounded video evaluation.
