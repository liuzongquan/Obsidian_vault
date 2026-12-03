---
title: "CALICO: Why Planning Agents Become Overconfident When Composing Heterogeneous World Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03945"
tags: ["CALICO", "异构世界模型", "过度自信"]
---

# CALICO: Why Planning Agents Become Overconfident When Composing Heterogeneous World Models

CALICO用成对校准的误差分布替代点预测组合异构世界模型，消除规划器过度自信并降低遗憾。

[阅读原文](https://arxiv.org/abs/2612.03945)

## 内容

arXiv:2612.03945v1 Announce Type: new
Abstract: The real world involves many mechanisms that are difficult for a single world model to capture comprehensively. Consequently, planning agents increasingly compose separately trained heterogeneous world models, each specialising in a different mechanism. However, composing these models through point predictions makes the planner overconfident. Point predictions ignore the residual errors that remain even between accurate models, so search selects exactly the plans whose failure risk is most underestimated. We propose pairwise-calibrated distributional composition (CALICO), which composes error distributions instead of point predictions. It calibrates the error of each connection from pairwise data alone. By propagating these errors through the frozen experts, it predicts each plan's expected return and failure probability. Thus, its risk estimates include these residual errors, so search no longer favours underestimated plans and regret grows only logarithmically in the number of candidates. Experiments on simulated composites and real production-line and wind-farm data show that it largely removes overconfidence and lowers regret on every data set. Code is available at https://github.com/Nihe404/CALICO.
