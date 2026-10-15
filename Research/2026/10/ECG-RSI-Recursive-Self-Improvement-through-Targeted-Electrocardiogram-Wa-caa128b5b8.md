---
title: "ECG-RSI: Recursive Self-Improvement through Targeted Electrocardiogram Waveform Evolution"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17718"
tags: ["ECG-RSI", "递归自改进", "心电波形"]
---

# ECG-RSI: Recursive Self-Improvement through Targeted Electrocardiogram Waveform Evolution

提出ECG-RSI递归自改进框架，三轮迭代把Qwen3.5-35B-A3B七基准平均问答准确率从34.57%升至56.04%。

[阅读原文](https://arxiv.org/abs/2610.17718)

## 内容

arXiv:2610.17718v1 Announce Type: new
Abstract: Electrocardiogram (ECG) models need supervision that targets evolving weaknesses and remains faithful to waveform evidence. We introduce ECG-RSI, a recursive self-improvement framework combining verified waveform synthesis with feedback-guided intervention search. Signal remeasurement verifies waveform edits; construction errors guide generator repair, while learner errors motivate interventions compared on a separate selection set. Across seven benchmarks, three rounds raise Qwen3.5-35B-A3B's mean question-answering accuracy from 34.57% to 56.04% and mean classification F1 from 24.27 to 34.03. Across the retained trajectory, the preferred supervision shifts from direct reinforcement to confusion-focused contrasts. Continued feedback correction yields diminishing external gains. These results motivate separating error diagnosis from intervention selection and checking whether gains on the feedback set transfer to independent benchmarks.
