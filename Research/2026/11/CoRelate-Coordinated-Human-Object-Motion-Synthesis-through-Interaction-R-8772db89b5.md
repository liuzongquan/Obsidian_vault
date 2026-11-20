---
title: "CoRelate: Coordinated Human-Object Motion Synthesis through Interaction Relations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25166"
tags: ["CoRelate", "人-物运动生成", "手部关系"]
---

# CoRelate: Coordinated Human-Object Motion Synthesis through Interaction Relations

用显式手-部件交互关系与任务反馈驱动的扩散框架生成全身人-物协同运动，改善接触与任务完成率。

[阅读原文](https://arxiv.org/abs/2611.25166)

## 内容

arXiv:2611.25166v1 Announce Type: new
Abstract: Human-object motion synthesis requires coordinated human participation as objects move toward specified goals. However, reaching object targets does not ensure that contact is established and maintained, while adjustments that improve contact may interfere with task completion. We introduce CoRelate, a diffusion framework that coordinates full-body human-object motion through explicit interaction relations and task feedback for rigid and articulated objects. We represent intended participation through hand-part relations that specify the participating hand, its part-relative reference position, and participation interval. These relations serve both as generation conditions and as references for measuring interaction realization. At each denoising step, a temporal refiner trained jointly with the generator combines relation deviations, task residuals, and motion features from the current prediction to jointly update human and object motion across the sequence. After generation, temporal motion correction addresses remaining contact failures by optimizing local motion segments while preserving object trajectories and protected human motion. Experiments demonstrate improved object-goal satisfaction, contact F1, and complete interaction success over the evaluated baselines. Ablation studies support the benefits of relation conditioning and the complementary roles of task and relation feedback.
