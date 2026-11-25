---
title: "RecordRoute: Auditing Agent Failures with Localization-Guided Diagnosis"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33022"
tags: ["RecordRoute", "Agent故障审计", "错误定位"]
---

# RecordRoute: Auditing Agent Failures with Localization-Guided Diagnosis

提出RecordRoute，将比较式记录定位与局部诊断耦合，在Who&When Pro四个官方指标上超过StepFinder与ASCon，联合准确率77.47%。

[阅读原文](https://arxiv.org/abs/2611.33022)

## 内容

arXiv:2611.33022v1 Announce Type: new
Abstract: Auditing failed agent executions requires identifying the responsible actor, the earliest decisive step, and the error mode. Representative supervised methods either focus on step localization or predict multiple attribution targets from shared trajectory representations. These methods do not use the localization result to select the text for mode diagnosis. To address this limitation, we propose RecordRoute, which couples comparative localization with local diagnosis. Specifically, it represents each record with word and character features and learns to rank records through comparisons within each trajectory. The selected record supplies the actor and step, while its text and metadata drive mode prediction. On controlled-injection Who&When Pro, RecordRoute outperforms StepFinder and ASCon on all four official metrics. With actor and step predictions fixed, local diagnosis reaches 77.47% pooled joint accuracy versus 69.28% for full-trace diagnosis. On natural failures from TraceElephant and CatchBench POST, it outperforms these baselines and three open LLMs in localization.
