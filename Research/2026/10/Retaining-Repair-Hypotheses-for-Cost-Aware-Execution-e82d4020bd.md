---
title: "Retaining Repair Hypotheses for Cost-Aware Execution"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.39410"
tags: ["修复假设", "成本感知", "执行选择"]
---

# Retaining Repair Hypotheses for Cost-Aware Execution

保留多个兼容的有限守卫修复假设，结合诊断观测选择执行路径与付费测试以降低成本。

[阅读原文](https://arxiv.org/abs/2610.39410)

## 内容

arXiv:2610.39410v1 Announce Type: new
Abstract: Several corrections of an executable model can fit the same observations while predicting different execution outcomes. We study a repair-to-execution interface that retains compatible finite guard repairs, conditions their weights on diagnostic and ordinary-execution observations, and uses their predictions to choose routes, priced tests, or a backup. On 24 synthetic two-stage devices, an equal mixture of a language-model-generated repair and a uniform belief over compatible repairs (the AI-weighted belief) lowers no-test cost by 2.14 percent relative to committing to the generated repair. Access charges can erase the benefit of diagnosis on isolated tasks, while repeated work can recover it under the AI-weighted belief. With normal-execution learning in every repeated-work arm, workload-valued testing costs 3.33 percent less than same-budget random selection under the AI-weighted belief. Weighting changes the comparison: uniform normal learning costs 540.75 less than AI-weighted normal learning on this cohort, with a device-paired interval excluding zero. Testing recovers part of that gap, but uniform normal learning still has a lower aggregate cost than AI-weighted workload-valued selection. Under uniform beliefs, information-gain selection has the lowest total among the compared selectors, while workload-valued testing costs more than normal learning. These results support retaining alternatives to a generated repair and evaluating diagnostic selection together with repair weighting and learning from execution.
