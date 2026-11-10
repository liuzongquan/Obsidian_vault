---
title: "Perceive-then-Plan: Layout-as-Policy for Monocular 3D Scene Layout Estimation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.25326"
tags: ["Layout-as-Policy", "3D布局", "策略学习"]
---

# Perceive-then-Plan: Layout-as-Policy for Monocular 3D Scene Layout Estimation

将单目3D布局估计建模为感知后规划，用Layout-as-Policy迭代优化布局。

[阅读原文](https://arxiv.org/abs/2605.25326)

## 内容

arXiv:2605.25326v3 Announce Type: replace
Abstract: Building structured 3D scene layouts from a single image requires reconciling visual observations with physical and spatial constraints, a challenge that is difficult to address with direct prediction alone. In this work, we formulate monocular 3D layout estimation as a perceive-then-plan problem with vision-language models, where a Perceiver first grounds the 3D objects and then a Planner iteratively refines the scene hypothesis through actions that improve physical plausibility while preserving consistency with the input image. We propose Layout-as-Policy (LaP), which casts the planning stage as a policy learning problem: 3D layouts are represented as structured states, and refined via discrete actions such as translation, rotation, and rescaling. Starting from an observation-aligned initialization with the geometry-enhanced Perceiver, the LaP Planner is trained to produce action sequences that progressively resolve geometric inconsistencies and enforce realistic spatial relations. To enable effective learning, we combine supervised trajectory initialization with preference-based optimization, allowing the model to learn corrective behaviors without requiring explicit reward engineering. This formulation transforms layout estimation from a one-shot prediction task into an iterative refinement process, enabling better handling of global constraints and complex object interactions. Experiments demonstrate that our approach produces layouts that are more physically coherent and better aligned with visual observations, while naturally supporting downstream tasks such as scene editing and manipulation.
