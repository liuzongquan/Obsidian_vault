---
title: "Effectiveness of Hidden-State Probes for Localizing Reasoning Failures"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22046"
tags: ["隐状态探针", "推理失败", "错误定位"]
---

# Effectiveness of Hidden-State Probes for Localizing Reasoning Failures

研究隐状态探针能否定位推理失败步骤，发现其难以区分失败类型且不如基于轨迹长度的规则。

[阅读原文](https://arxiv.org/abs/2610.22046)

## 内容

arXiv:2610.22046v1 Announce Type: cross
Abstract: Verifying the final answer of a long reasoning trace may show that the trace is wrong but it does not distinguish three cases. The problem may lie beyond the model's capability, another attempt would succeed, or one step in an otherwise recoverable trace made the trace fail. Standard hidden-state probes are trained on final-answer correctness, a label that conflates these cases. Monte Carlo rollouts distinguish the cases and locate the failing step at additional inference cost. We test the hidden states of 4B and 8B reasoning models for the failure type and the failing step and compare each probe with the strongest baseline that uses no hidden states. On incorrect 8B traces, the confidence probe, a calibrated correctness probe at a midpoint cutoff, misses 81% of cases in which a single step makes the trace unrecoverable and 47% of cases in which another attempt would succeed. A probe with a different training design over the same states reverses the ordering of these two kinds of failure, so either ordering can be read from those states. At both scales, no single tested probe locates the failing step more accurately than a rule based only on trace length, and at 4B a probe trained to predict that step fails to outperform this rule in any of 10 runs on identical traces. The confidence probe therefore indicates that an answer is wrong, but its failure-type ordering depends on its training design.
