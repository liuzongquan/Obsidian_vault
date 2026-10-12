---
title: "GOTT: Object-centric Dexterous Manipulation with a Reusable Cross-Embodiment Primitive"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.03861"
tags: ["GOTT", "灵巧操作", "跨本体"]
---

# GOTT: Object-centric Dexterous Manipulation with a Reusable Cross-Embodiment Primitive

提出GOTT跨本体接触获取原语，实现多指灵巧手在多样物体和手型上的稳定接触与物体轨迹跟踪。

[阅读原文](https://arxiv.org/abs/2610.03861)

## 内容

arXiv:2610.03861v2 Announce Type: replace-cross
Abstract: Foundation models and large-scale human data provide rich sources of manipulation intent, but translating this intent into multi-fingered robot behavior remains difficult. Dexterous hands still lack a reusable low-level primitive that reliably establishes contact across tasks and embodiments. We propose GOTT, a reach-acquire-move framework built around a single cross-embodiment contact-acquisition primitive. Given a robot-agnostic object trajectory and a reach specification, GOTT first brings the hand near a task-relevant contact region. The shared closed-loop primitive then establishes stable contact from this approximate initialization, and a pose-conditioned controller tracks the desired object motion. Reach specifications may come from future-aware planning, external models, or human demonstrations, while the primitive and tracking backend remain unchanged. Simulation and real-world experiments show that GOTT is able to establish robust contact across diverse objects, arm-hand platforms, and seen and unseen hand morphologies. It also consistently improves end-to-end task success over open-loop grasp execution.
