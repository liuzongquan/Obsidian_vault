---
title: "Auditing Current-Vector Selectivity in Cross-Model Residual Transfer"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38621"
tags: ["残差迁移", "当前向量选择性", "匹配替换"]
---

# Auditing Current-Vector Selectivity in Cross-Model Residual Transfer

提出匹配其他实例替换诊断，量化跨模型残差迁移的当前向量选择性，Moral Stories上金标margin提升1.913。

[阅读原文](https://arxiv.org/abs/2611.38621)

## 内容

arXiv:2611.38621v1 Announce Type: new
Abstract: Cross-model residual interventions can change a receiver's output without showing that the transferred vector is specific to the current instance. We develop matched other-instance substitution, an oracle-oriented receiver-side diagnostic that compares the current vector with an equal-norm donor while keeping answer orientation and the receiver interface fixed. The current-minus-donor contrast measures current-vector selectivity relative to the assigned donor. We test five open-weight checkpoints in two overlapping three-model systems on Moral Stories and XStoryCloze. On Moral Stories, HET-3 current vectors increase gold margin by 1.913 (simultaneous 95% CI [1.370, 2.455]) and accuracy by 8.63 percentage points relative to matcher-nearest same-answer donors. In a prespecified XStoryCloze study, Qwen-aligned current vectors yield a smaller +0.226 margin effect (simultaneous 95% CI [0.082, 0.370]) over position-matched, content-similar donors, without an accuracy gain. The contrast separates decision-level current-vector effects from graded margin shifts at a fixed residual interface.
