---
title: "SafeCasa: A Benchmark Dataset for Physical Safety in Household Robotic Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38430"
tags: ["SafeCasa", "物理安全", "家用机器人"]
---

# SafeCasa: A Benchmark Dataset for Physical Safety in Household Robotic Manipulation

发布SafeCasa数据集，用安全/成功四类轨迹解耦任务结果与物理安全，并标注危险起始事件。

[阅读原文](https://arxiv.org/abs/2611.38430)

## 内容

arXiv:2611.38430v1 Announce Type: cross
Abstract: Robot manipulation policies are commonly evaluated by task success, yet successful task completion does not necessarily imply safe execution. A robot may complete the assigned task while still exhibiting physically unsafe behaviors, such as drops or unintended collisions. To address this gap, we introduce SafeCasa, a benchmark dataset for visual safety reasoning in household robot manipulation. SafeCasa explicitly disentangles task outcomes from physical safety through four trajectory categories: safe-success, safe-failure, unsafe-success, and unsafe-failure. The dataset covers drop- and collision-related hazards and provides fine-grained annotations. Using SafeCasa, we evaluate pretrained vision-language models and fine-tune them to predict safety outcomes and localize unsafe onset events from multi-view trajectory observations. Experiments show that fine-tuning with SafeCasa improves unsafe behavior detection and onset localization compared with zero-shot inference. However, the remaining gap on the Policy-Rollout test set shows that physical safety reasoning remains challenging, positioning SafeCasa as a useful benchmark for evaluating safety-aware embodied foundation models.
