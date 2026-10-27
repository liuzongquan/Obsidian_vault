---
title: "IGG: A Benchmark for Interactive GUI Grounding under Visibility Constraints"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32536"
tags: ["IGG基准", "GUI Grounding", "可见性约束"]
---

# IGG: A Benchmark for Interactive GUI Grounding under Visibility Constraints

发布交互式GUI定位基准IGG，含601个任务；人类达94.6%，GPT-5.5为79.4%，开源VLM仅31.6%。

[阅读原文](https://arxiv.org/abs/2610.32536)

## 内容

arXiv:2610.32536v1 Announce Type: new
Abstract: GUI grounding benchmarks ask whether an agent can localize a target that is already visible in a static screenshot. Real interfaces often violate this assumption: a target may be off-screen, appear only after a state change or hover, remain occluded, or become actionable after a delay. This leaves the ability to recover target visibility unevaluated. To measure this reveal step, we introduce Interactive GUI Grounding (IGG), a benchmark in which an agent must first make the target visible through interaction and then click it. IGG contains 601 tasks across 16 controllable GUI environments and seven visibility-constraint sub-types, with a compact action space of scrolling, moving, dragging, waiting, and clicking. In our human study, participants achieve 94.6% accuracy, while GPT-5.5 reaches 79.4% and the strongest evaluated open-source VLM reaches only 31.6%. To identify the source of this gap, we conduct two controlled interventions. Telling Qwen3-VL which interaction to perform raises its accuracy only from 30.8% to 33.9%, whereas performing the interaction for the model raises it to 81.9%. The bottleneck is executing the reveal interaction, not recognizing the target once it is exposed. We further show that this capability is learnable, demonstrating that visibility recovery can be strengthened consistently across model families.
