---
title: "PhysCodeGym: Benchmarking Coding Agents for Physically Verifiable 4D Reconstruction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17288"
tags: ["PhysCodeGym", "4D重建", "编码Agent"]
---

# PhysCodeGym: Benchmarking Coding Agents for Physically Verifiable 4D Reconstruction

发布PhysCodeGym基准，含156任务评测编码Agent从视频构建物理可验证的4D重建。

[阅读原文](https://arxiv.org/abs/2610.17288)

## 内容

arXiv:2610.17288v1 Announce Type: new
Abstract: Building physical simulations from video requires coding agents to translate observations into executable models and refine them through tool use. We introduce PhysCodeGym, a benchmark for physically verifiable 4D reconstruction with $156$ tasks covering rigid-body, liquid, deformable, and wind-driven motion. Agents autonomously inspect videos, write and run Blender programs, and revise their scenes using simulation feedback. Six metrics combine rule-based measurements with rubric-based judgments to assess visual and physical reconstruction quality. Program inspection, scene measurements, and counterfactual interventions test physical consistency under original and modified conditions. Experiments with frontier coding agents reveal a tradeoff between artifact quality and completion across reasoning-effort settings, while harness comparisons and agent traces link verification behavior with reconstruction performance. Case studies show that matching visible objects and events can coexist with physical defects. Counterfactual tests further expose latent contact and support failures in reconstructions that pass ordinary physical checks, highlighting the gap between reproducing observations and building reliable physical models. Code is available at https://github.com/ShaoShuai0605/PhysCodeGym.
