---
title: "Reading Uncertainty from Frozen World Models for Visual Planning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41027"
tags: ["世界模型", "不确定性", "视觉规划"]
---

# Reading Uncertainty from Frozen World Models for Visual Planning

在冻结世界模型上训练热图读出网络给CEM更可分的代价，积木抓取成功率86.3%对59.8%。

[阅读原文](https://arxiv.org/abs/2611.41027)

## 内容

arXiv:2611.41027v1 Announce Type: cross
Abstract: A frozen visual world model makes one deterministic prediction for each candidate action, and this prediction is imperfect. Two candidates can therefore look equally successful in the prediction, but one may fail. A cost that scores only the predicted outcome cannot tell them apart. For example, a coordinate keypoint cost can rank a grasp that leaves a block on the table above one that lifts it. We train a readout network on rollouts of the frozen model. Given a prediction, it outputs a heatmap of where each query point will actually be. We rank candidates by the overlap between predicted and goal heatmaps. This gives CEM a more discriminative optimization signal where point costs are flat. Neither the world model nor the planner is changed. Our analysis shows that a point readout loses two kinds of information. It ties candidates that differ only in their probability of success, and near the goal it ignores how dispersed the prediction is. The heatmap overlap cost keeps both. In a block-lifting task, it succeeds in 86.3% of episodes, compared with 59.8% for the coordinate keypoint cost and 73.5% when the same heatmaps are scored by their peaks. It also has the highest average success rate on PushT, Wall and PointMaze with DINO-WM and DDP-WM.
