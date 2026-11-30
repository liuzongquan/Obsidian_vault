---
title: "Apollo World: Building Driveable Worlds at Scale"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36445"
tags: ["Apollo World", "世界模型", "自动驾驶"]
---

# Apollo World: Building Driveable Worlds at Scale

提出Apollo World智能体多模态世界模型，用交互智能体驱动自动驾驶场景演化。

[阅读原文](https://arxiv.org/abs/2611.36445)

## 内容

arXiv:2611.36445v1 Announce Type: cross
Abstract: Autonomous driving requires experience with rare and unfamiliar situations, as well as interactions that change in response to the vehicle's actions. Driving logs provide an essential foundation, but each recording captures only one realization of a scene: one route, one set of conditions, and one sequence of interactions. To model how these interactions unfold under different driving decisions, we introduce Apollo World, an agentic multimodal world model for autonomous driving. Apollo World builds an Agentic World in which traffic participants are modeled as interacting AI-driven agents. Each agent pursues its own goal and adapts its behavior to the ego vehicle and other agents. These interactions drive world evolution, while Generative World jointly produces the corresponding multi-view camera and LiDAR observations in causal order. Generation is conditioned on predicted agent states through either layouts or, where reconstructions are available, Gaussian renderings of the reconstructed scene, which provide captured geometry and appearance. Apollo World enables autonomy stacks to explore driving worlds beyond recorded experience through closed-loop interaction, from individual scenarios to continuous virtual rides analogous to complete robotaxi trips. Scenario-level interactions support focused exploration and learning in controlled driving situations; trip-level interactions support training and evaluation through sustained experience as decisions and their consequences unfold over an entire journey.
