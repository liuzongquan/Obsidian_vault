---
title: "Frozen Task Modules as Router Views for Rehearsal-Free Class-Incremental Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05306"
tags: ["类增量学习", "路由视图", "任务模块"]
---

# Frozen Task Modules as Router Views for Rehearsal-Free Class-Incremental Learning

论文提出Router Views把冻结任务模块转为路由器，免回放且准确率最多提升2.16点。

[阅读原文](https://arxiv.org/abs/2612.05306)

## 内容

arXiv:2612.05306v1 Announce Type: new
Abstract: Rehearsal-free class-incremental learners often adapt a frozen Transformer with one module per task. Per-task adaptation faces two problems. (1) Routing bound. A wrong task assignment excludes the true class. In an analytic learner, per-task low-rank adaptation improves accuracy by up to 10.33 percentage points with true task labels, whereas the improvement under predicted routing does not exceed 1.61 points. (2) Incomparable heads. Task-specific heads score disjoint class sets, which precludes direct comparison of head scores. Consequently, direct score comparison cannot exploit the adapted features of the task modules for task assignment. To exploit the adapted features for routing and thereby address both problems, this paper proposes Router Views, which turn frozen task modules into routers. Trained task modules remain frozen and continue to accumulate ridge-regression statistics as later tasks arrive. Sequential routing then combines heads that score the same remaining classes, making head scores comparable. Router Views offer three advantages: no stored images, no separately trained router or score calibration, and extra computation only for uncertain images through a task-margin gate. Extensive experiments on five benchmarks demonstrate that Router Views significantly improve the accuracy of the analytic learner by up to 2.16 points, with lower forgetting and less than twice the original inference cost. Applied to a prompt-based learner without retraining, Router Views also improve accuracy by up to 1.48 points.
