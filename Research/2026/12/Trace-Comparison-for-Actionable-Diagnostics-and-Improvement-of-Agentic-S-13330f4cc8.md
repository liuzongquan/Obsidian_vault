---
title: "Trace Comparison for Actionable Diagnostics and Improvement of Agentic Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04118"
tags: ["轨迹比较", "代理诊断", "AgMentor"]
---

# Trace Comparison for Actionable Diagnostics and Improvement of Agentic Systems

提出轨迹比较分析定位代理系统失败的最早行为差异，并在三个系统中验证改进。

[阅读原文](https://arxiv.org/abs/2612.04118)

## 内容

arXiv:2612.04118v1 Announce Type: cross
Abstract: Teams build agentic systems on a frontier language model, then move to a smaller and cheaper one for production. Performance drops, and neither benchmark scores nor raw execution traces tell a developer which part of the system broke. We present comparison analytics, a capability deployed in IBM AgMentor that treats a successful run as a demonstration and finds where a failed run of the same task first departs from it. Comparing the two runs component by component localizes the earliest behavioral difference rather than the symptoms that follow from it, and pooling those differences across many runs yields recurring failure patterns with proposed changes that a developer reviews, applies and revalidates. Across three agentic systems, trace-guided changes improve task success and run-to-run reliability. In the CUGA backbone-migration experiment, they recover roughly $40\%$ of the AppWorld performance lost when the backbone is swapped; in self-comparison, they substantially improve run-to-run consistency. The results suggest that the approach is most useful when failures reflect unreliable behavior rather than a fundamental capability gap.
