---
title: "DrawScore: Evaluating Generated CAD Models against Engineering Drawings"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24681"
tags: ["DrawScore", "CAD生成", "工程图评估"]
---

# DrawScore: Evaluating Generated CAD Models against Engineering Drawings

提出DrawScore将CAD模型投影为三视图并沿曲线施加饱和惩罚，更敏感评估局部制造错误，也可作为强化学习奖励。

[阅读原文](https://arxiv.org/abs/2611.24681)

## 内容

arXiv:2611.24681v1 Announce Type: new
Abstract: Automatic CAD generation is commonly evaluated with volumetric IoU, Chamfer Distance, and surface F-score, which barely penalize local errors that occupy only a small fraction of a part's volume or surface area, such as a misplaced hole or a slot on the wrong face, even though such errors are critical to manufacturing. We formalize these metrics in a unified integral form and show that the weight of a local error decays as the $(k+q)$-th power of its size, where $k$ is the dimension of the integration domain and $q$ is determined by the penalty function. Guided by this analysis, we propose DrawScore, which projects both models into three orthographic views with visible and hidden lines, as in engineering drawings, and applies a saturating penalty along the projected curves, so that the weight of a local error decays only linearly. Controlled experiments confirm the predicted decay orders, and on outputs of existing CAD generation agents, DrawScore exposes errors in outputs that IoU rates as nearly perfect. DrawScore further improves generation as a reinforcement learning reward and, for CAD generation from engineering drawings, serves as a test-time verifier without 3D ground truth or an additional reward model. Our code is available at https://github.com/UESTC-Simon/DrawScore.
