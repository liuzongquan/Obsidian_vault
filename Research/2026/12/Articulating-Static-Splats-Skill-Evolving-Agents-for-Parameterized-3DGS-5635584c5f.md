---
title: "Articulating Static Splats: Skill-Evolving Agents for Parameterized 3DGS via Replay-based Policy Improvement"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03233"
tags: ["ARISE-GS", "3DGS", "LLM代理"]
---

# Articulating Static Splats: Skill-Evolving Agents for Parameterized 3DGS via Replay-based Policy Improvement

提出ARISE-GS技能进化代理，将静态3DGS转化为可参数化articulation表示。

[阅读原文](https://arxiv.org/abs/2612.03233)

## 内容

arXiv:2612.03233v1 Announce Type: cross
Abstract: Articulating a static 3D Gaussian Splatting (3DGS) asset enables controllable interaction with visual reconstructions, supporting interactive digital twins and virtual environments. LLM agents offer a promising route by combining semantic priors of object functionality with programmatic execution. However, plausible reasoning can yield structurally inconsistent edits, and repeated trial and error does not automatically become reusable construction expertise. Skills can turn successful repairs into reusable expertise, but their transferability across objects must be validated. Effective skill selection also requires considering the current structural state and expected recovery benefit. We introduce ARISE-GS (Articulation via Replay-based policy Improvement and Skill Evolution for Gaussian Splatting), skill-evolving agents that transform static Gaussian assets into Parameterized 3DGS of a Part-Joint-Motion Gaussian representation. Evaluator-Guided Gaussian Parameterization combines a Native-3D Structural Evaluator with Skill-Augmented LLM Agents, grounding flexible execution in explicit asset structure and actionable three-dimensional feedback. Replay-Validated Skill Evolution converts local repair experience into validated, reusable procedures, supporting capability accumulation across objects. Description-Conditioned DQN Curator learns context-dependent skill values through replay-based policy improvement, directing skill use according to expected recovery benefit and execution cost. Experiments demonstrate improved articulation recovery and reduced execution costs with parameterized 3DGS representation.
