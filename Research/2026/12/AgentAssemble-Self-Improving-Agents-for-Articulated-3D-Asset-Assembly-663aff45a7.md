---
title: "AgentAssemble: Self-Improving Agents for Articulated 3D Asset Assembly"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40798"
tags: ["3D装配智能体", "自改进", "ArtiAssembly"]
---

# AgentAssemble: Self-Improving Agents for Articulated 3D Asset Assembly

提出AgentAssemble自改进框架与ArtiAssembly基准，新类别装配适应度从0.474提升至0.681。

[阅读原文](https://arxiv.org/abs/2611.40798)

## 内容

arXiv:2611.40798v1 Announce Type: new
Abstract: Articulated 3D assets, doors, drawers, faucets, appliances, are essential ingredients for physical simulation, embodied AI training, and interactive content, yet authoring them remains expensive, because every part must be placed at the right pose and scale and every joint must be given the right pivot and axis. Feed-forward models are trained on a fixed set of categories and struggle with out-of-distribution objects, and procedural scripts must be written by hand for every new category. LLM agents that operate 3D tools generalize further, but they follow a procedure that a human writes once, so the same mistakes recur on every object. We instead let this procedure, the agent's Skill, improve from its own experience. An LLM-driven agent is given separate part meshes, a reference image, and a kinematic template, and must produce a valid description file. We present AgentAssemble, a self-improvement framework with two nested loops. In the inner Runtime Assembly Loop, an Executor agent assembles the parts under the current Skill, while a Runtime Validator script checks intermediate results without ground truth. In the outer Self-Improvement Loop, a GT-based Evaluator script scores each predicted URDF kinematically, invariant to naming, axis sign, and offset placement, and a Skill Evolver agent rewrites the Skill, including its checks and helper tools, from the resulting diagnostics. Both loops run on a lightweight, agent-native simulation and rendering engine on which many agents assemble in parallel. We also introduce ArtiAssembly, a benchmark of 300 articulated objects with ground-truth URDFs and sanitized part meshes. Experiments show that, through self-improvement alone and without any human edit, AgentAssemble raises the fitness on objects of held-out categories from 0.474 to 0.681, and that the improved Skill transfers to other Executor models.
