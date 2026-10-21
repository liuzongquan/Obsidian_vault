---
title: "NeoWorld-3: From Pixels to Code-Defined Physical Worlds"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27690"
tags: ["NeoWorld-3", "编码智能体", "可仿真3D世界"]
---

# NeoWorld-3: From Pixels to Code-Defined Physical Worlds

提出NeoWorld-3编码智能体框架，从视觉观测生成可执行程序化3D世界，并在真实双臂机器人零样本执行操作。

[阅读原文](https://arxiv.org/abs/2610.27690)

## 内容

arXiv:2610.27690v1 Announce Type: new
Abstract: Simulation-ready world reconstruction demands physical interactivity beyond visual realism, which existing black-box 3D generation fails to deliver. We present NeoWorld-3, a coding-agent framework that reconstructs interactive 3D worlds from visual observations via tunable, executable programs. At its core, NeoSDK provides the underlying computational engine for low-level geometries, part composition, differentiable parameter refinement, and physics validation. At the same time, NeoMCP exposes these capabilities as structured, tool-callable APIs for vision-language agents to visually inspect, edit code, and iteratively refine programs. Through a hierarchical coordinator-worker architecture, the framework scales seamlessly from standalone articulated objects to complex compositional scenes. Evaluations across object-level and scene-level reconstruction benchmarks demonstrate that NeoWorld-3 achieves state-of-the-art geometric fidelity and physical readiness. Crucially, manipulation trajectories planned within our reconstructed twins achieve successful zero-shot execution on a physical dual-arm robot, completing the Real-Sim-Real loop.
