---
title: "Evaluating Exact Output and Checkpoint-State Prediction in Real Programs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.11889"
tags: ["程序输出预测", "检查点状态", "CRUXEval扩展"]
---

# Evaluating Exact Output and Checkpoint-State Prediction in Real Programs

构建400例Python/C++程序输出与循环内检查点状态预测基准，最强设置短轨迹输出93.0%，长轨迹与状态任务降至63-77%。

[阅读原文](https://arxiv.org/abs/2610.11889)

## 内容

arXiv:2610.11889v2 Announce Type: replace-cross
Abstract: We present a benchmark for predicting final output and checkpoint state from source and input alone. It extends CRUXEval-style output prediction with paired shorter- and longer-trace inputs and checkpoints inside and after a loop. The benchmark contains 400 cases from 371 Python and C++ programs, evaluated under seven settings from four model families without tools or code execution. Of 11,200 planned predictions, 11,151 produced gradable responses. Reasoning-enabled settings outperform their off counterparts by 33.1 to 55.2 percentage points on completed responses. The strongest setting scores 93.0% on shorter-trace final output, 77.0% on longer-trace final output, and 65.5% and 63.5% on the two state tasks; these scores also hold when missing responses count as wrong. Across 2,397 matched Python comparisons with identical source, changing to the longer-trace input yields 528 correct-to-wrong changes and 147 reversals. Source-clustered analyses preserve this accuracy gap, while adjusted Python models give no evidence of a positive incremental association between cumulative state load and error. Changed inputs and checkpoint tasks alter several factors together, so the gaps do not isolate trace length or an internal state-tracking mechanism. The benchmark exposes errors hidden by short-output scores alone.
