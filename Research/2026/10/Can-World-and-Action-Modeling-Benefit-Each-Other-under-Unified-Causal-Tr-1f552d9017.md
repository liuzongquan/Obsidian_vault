---
title: "Can World and Action Modeling Benefit Each Other under Unified Causal Training?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21095"
tags: ["OneWM", "世界模型", "动作学习"]
---

# Can World and Action Modeling Benefit Each Other under Unified Causal Training?

提出OneWM统一因果训练框架，验证世界建模与动作生成在共享视频-动作架构中相互促进。

[阅读原文](https://arxiv.org/abs/2610.21095)

## 内容

arXiv:2610.21095v1 Announce Type: new
Abstract: World and action modeling are closely related, yet their reciprocal benefits under unified causal training remain unclear. We introduce OneWM, a simple framework for unified causal training that treats actions as both conditions for world prediction and targets for policy learning within a shared video-action architecture. Using this framework, we investigate whether learning forward dynamics conditioned on specified actions improves action learning, and whether learning to generate actions in turn improves action-conditioned world modeling. We use LIBERO, LIBERO-Plus, and RoboCasa365 as embodied testbeds to evaluate both policy learning and world modeling, complemented by real-world policy experiments. Learning the visual consequences of specified actions improves policy performance and generalization across changing scenes. In turn, action learning improves multi-view world-prediction fidelity under the same architecture. Together, these results answer both questions positively, supporting reciprocal benefits between world modeling and action generation under unified causal training.
