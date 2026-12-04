---
title: "GuidedVTLA: Where Proactive Tactile Guidance Meets Reactive Tactile Refinement"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05631"
tags: ["GuidedVTLA", "触觉引导", "接触丰富操作"]
---

# GuidedVTLA: Where Proactive Tactile Guidance Meets Reactive Tactile Refinement

提出慢快结合的视觉-触觉-语言-动作模型GuidedVTLA，用触觉时序动态做主动阶段引导与反应式细化，在两个真实机器人平台的多阶段接触任务上表现更优。

[阅读原文](https://arxiv.org/abs/2612.05631)

## 内容

arXiv:2612.05631v1 Announce Type: cross
Abstract: Multi-stage contact-rich manipulation requires robots to dynamically adapt global execution strategies across contact stages while responding to local contact changes in real time. However, existing methods primarily use touch as reactive feedback, leaving its potential for contact-stage guidance underexplored. In this work, we view touch as a coin with two complementary sides: locally, it provides reactive feedback on instantaneous contact, while globally, its temporal dynamics offer proactive contact-stage guidance. By exploring the temporal dynamics of optical tactile sensing, we combine cumulative tactile motions and transient differences into a compact representation that captures complementary cues for contact stages and transitions and serves as shared guidance. Building on this shared guidance, we propose GuidedVTLA, a slow-fast Vision-Tactile-Language-Action (VTLA) model that integrates proactive tactile guidance with reactive tactile refinement. Specifically, the slow expert uses the shared proactive guidance to route a contact-aware Mixture-of-Experts for adaptive action generation, while the fast expert uses temporal tactile cues to refine the action chunk during execution, with the shared guidance modulating refinement strength. Furthermore, motivated by the concentration of action trajectory energy in low-frequency modes, we restrict refinement to a compact spectral subspace, reducing the prediction dimension and promoting temporally smooth refinement. Experiments on multi-stage contact-rich tasks across two real-world robot platforms and in simulation demonstrate the superiority and robustness of GuidedVTLA.
