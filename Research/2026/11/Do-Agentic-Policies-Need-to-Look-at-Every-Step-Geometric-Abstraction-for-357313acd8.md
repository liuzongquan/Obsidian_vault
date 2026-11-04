---
title: "Do Agentic Policies Need to Look at Every Step? Geometric Abstraction for Reasoning and Action"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05058"
tags: ["机器人策略", "几何抽象", "多模态推理"]
---

# Do Agentic Policies Need to Look at Every Step? Geometric Abstraction for Reasoning and Action

把常规空间推理从图像迁移到符号化3D几何状态，减少重复多模态查询并提升多步操作完成率。

[阅读原文](https://arxiv.org/abs/2611.05058)

## 内容

arXiv:2611.05058v1 Announce Type: cross
Abstract: Recent multimodal language models can reason directly about robot scenes, but it is unclear whether they need to repeatedly reinterpret raw visual observations at every step of an interaction. We propose shifting routine spatial reasoning from images to text and symbols through a 3D geometric abstraction that is refreshed locally from observations and read directly by the language models. Specifically, our interface represents scene geometry via typed, evidence-aware symbolic references to object parts, grounds them from calibrated RGB-D, and returns compact textual checkpoints with metric residuals after each action. Symbolic task structure can thus be reused across decisions while metric values are rebound to the current scene, with direct visual reasoning invoked only on demand. Across offline policy synthesis and continuous online execution, reasoning over grounded text and symbols improves multi-step manipulation completion while substantially reducing repeated multimodal queries, positioning explicit geometric state as an effective substrate for agentic robot policies.
