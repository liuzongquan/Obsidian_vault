---
title: "SurgCast: Action-Conditioned Future Skeletons for Controllable Surgical World Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15645"
tags: ["SurgCast", "手术世界模型", "未来骨架"]
---

# SurgCast: Action-Conditioned Future Skeletons for Controllable Surgical World Models

提出SurgCast以动作条件未来骨架控制手术视频生成，教师FVD最多降低67.3%。

[阅读原文](https://arxiv.org/abs/2610.15645)

## 内容

arXiv:2610.15645v1 Announce Type: new
Abstract: Surgical world models must turn prospective robot actions into visually faithful, structurally consistent instrument motion. We introduce SurgCast, which predicts future instrument skeletons from current structure, robot state, and future actions, then uses the forecast to control video generation. Dual-path injection combines skeleton geometry with derived, instrument-specific motion descriptors through geometric residuals and conditioning modulation. Both paths complement native action conditioning and are retained in a four-step causal student. On SutureBot and SRTH-Porcine-Cholei, the teacher and student improve all seven reported quality and instrument-consistency metrics over their respective direct-action baselines; teacher FVD decreases by 37.6% and 67.3%. Ablations show that future actions improve skeleton prediction and that combining both injection paths performs best across all six metrics under predicted skeletons. These results support using predicted articulated structure and its motion semantics as a control interface for surgical video prediction. Project videos and examples are available at https://surgcast.netlify.app/.
