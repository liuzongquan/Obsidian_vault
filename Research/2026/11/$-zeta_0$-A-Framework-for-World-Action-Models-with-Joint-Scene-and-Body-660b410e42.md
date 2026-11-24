---
title: "$\\zeta_0$: A Framework for World Action Models with Joint Scene and Body Foresight in Humanoid Control"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29277"
tags: ["ζ_0", "GR00T", "人形机器人"]
---

# $\zeta_0$: A Framework for World Action Models with Joint Scene and Body Foresight in Humanoid Control

提出ζ_0框架，在共享潜空间同时预见未来视觉特征与关节轨迹，GR00T N1.7上七任务平均成功率79.5%。

[阅读原文](https://arxiv.org/abs/2611.29277)

## 内容

arXiv:2611.29277v1 Announce Type: cross
Abstract: World Action Models anticipate visual outcomes to guide robot actions, yet humanoid interaction also depends on how the robot's body responds. Visual foresight alone can miss body motion, while latent-distance losses do not directly supervise action responses. We present $\zeta\_0$, a framework that turns vision-language-action policies into World Action Models by foreseeing future visual features and measured joint trajectories in a shared latent representation. During training, a teacher conditioned on recorded futures provides a reference action response, and dual-response transfer trains the causal predictor to match it through the teacher and the executing policy. All components are trained jointly, and deployment uses only causally predicted futures. On seven HumanoidArena tasks, $\zeta\_0$ built on $\Psi\_0$ and GR00T N1.7 reaches 63.6% and 79.5% mean success, 18.8 and 9.0 points above these bases. On six real-world tasks, it reaches 78.3% and 85.0%, gains of 16.7 and 10.0 points. On GR00T, its 79.5% tops all compared seven-task joint policies. Project page: https://chenyizhi123.github.io/zeta0-project/
