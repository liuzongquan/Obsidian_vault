---
title: "StepControl: Long-Horizon Human Motion Generation from Foot-Contact Schedules"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38153"
tags: ["StepControl", "足部接触", "动作生成"]
---

# StepControl: Long-Horizon Human Motion Generation from Foot-Contact Schedules

提出以未来左右脚触地时间表为条件的自回归扩散模型，可生成长时序全身动作并响应节奏、跛行等编辑。

[阅读原文](https://arxiv.org/abs/2610.38153)

## 内容

arXiv:2610.38153v1 Announce Type: new
Abstract: Controllable human motion generation has largely focused on specifying what action should occur or where the body should move. We study a complementary question: can full-body motion be controlled by specifying only when each foot contacts the ground? We introduce StepControl, an autoregressive diffusion model conditioned on a future binary left/right foot-contact schedule, without requiring target root and body poses, or semantic prompts. StepControl represents contact as explicit temporal events and injects them through dedicated cross-attention with classifier-free guidance. We further introduce a stochastic mixture noise schedule and warmup strategy for stable long-horizon autoregressive generation. Experiments show that StepControl follows prescribed contact timing more accurately than adapting existing spatially guided motion generators to contact constraints. It maintains effective contact control over long continuous rollouts and responds to edited schedules such as cadence changes, stop-and-go pauses, limping gaits, and bilateral jumping. Our results show that minimal foot-contact schedules provide an effective and intuitive temporal interface for controllable motion generation.
