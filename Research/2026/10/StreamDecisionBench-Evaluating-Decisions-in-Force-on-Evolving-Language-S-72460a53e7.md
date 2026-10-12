---
title: "StreamDecisionBench: Evaluating Decisions in Force on Evolving Language Streams"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.38612"
tags: ["在效准确率", "流式决策", "语言流"]
---

# StreamDecisionBench: Evaluating Decisions in Force on Evolving Language Streams

发布StreamDecisionBench与在效准确率指标，评测15种模型设置，最佳系统仅约三分之二时间决策正确。

[阅读原文](https://arxiv.org/abs/2609.38612)

## 内容

arXiv:2609.38612v3 Announce Type: replace
Abstract: Language models increasingly make real-time decisions in applications that apply the latest answer until a newer one arrives. A late answer can prolong an outdated decision, such as a call recorder still running while a customer reads out card details, an error offline accuracy misses. We make three contributions. First, we release StreamDecisionBench (SDB), a dataset of eight streaming scenarios in four application families, with executable reference decisions derived from public rules. Second, we propose an evaluation protocol and a metric, in-force accuracy: the share of time the applied decision is correct across update intervals of 0.5-8 s. It reflects accuracy and latency jointly, attributing each error to judgment, latency or both. Third, we evaluate fifteen single-model settings, and this attribution separates speed-limited from judgment-limited models: slower, more accurate models lose 42-47% of the time to outdated answers, a fast model 35% to wrong ones. We therefore test hybrids in which a slow model corrects a fast one; with the right pairing and configuration, a hybrid outperforms every single model. However, even the best evaluated system keeps a correct decision in force only about two-thirds of the time, leaving a substantial gap for real-time use.
