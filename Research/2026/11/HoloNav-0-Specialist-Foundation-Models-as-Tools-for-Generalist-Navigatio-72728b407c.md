---
title: "HoloNav-0: Specialist Foundation Models as Tools for Generalist Navigation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36834"
tags: ["HoloNav-0", "导航", "R2R-CE"]
---

# HoloNav-0: Specialist Foundation Models as Tools for Generalist Navigation

提出把专家基础模型作为外部工具的通用导航架构HoloNav-0，R2R-CE未见val成功率71.6%。

[阅读原文](https://arxiv.org/abs/2611.36834)

## 内容

arXiv:2611.36834v1 Announce Type: cross
Abstract: Generalist navigation requires diverse perceptual and reasoning capabilities to support tasks such as instruction following and object search. Recent generalist navigation models typically learn these capabilities within an end-to-end policy, so adding or improving individual capabilities can require further training of the navigation model. We argue that a navigation decision model need not master every capability itself; it can instead use independently pretrained specialist models as external tools to expand navigation capabilities without retraining the decision model. We present HoloNav-0, a unified navigation architecture that combines generalist learning with modular extensibility. We train a single decision policy jointly for route following and object search and use specialist foundation models as external tools that can be replaced independently without retraining the policy. Perception tools recover missing depth and reconstruct panoramic context, foresight tools generate future observations conditioned on candidate moves, and verification tools ground targets to validate the decision model's stopping proposals. This separation offers two benefits. First, compatible tool backends can be replaced or upgraded while keeping the decision model fixed, providing a path to benefiting from advances in specialist models. Second, perception tools enable one checkpoint to operate across panoramic and forward-facing RGB and RGB-D configurations without sensor-specific fine-tuning. HoloNav-0 achieves competitive performance in both vision-and-language navigation and object-goal navigation with one shared decision model. Specifically, it attains success rates of 71.6% on R2R-CE val-unseen and 56.7% on HM3D-OVON val-unseen.
