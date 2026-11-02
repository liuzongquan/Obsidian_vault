---
title: "SketchDirector: Complex Scene Sketching via Agentic Layout Reasoning and Detail Refinement"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41260"
tags: ["SketchDirector", "场景素描", "布局推理"]
---

# SketchDirector: Complex Scene Sketching via Agentic Layout Reasoning and Detail Refinement

提出多概念场景素描智能体框架，用LLM分解草图资产、智能体推理布局并用扩散先验细化细节，同时发布MCSketch8K数据集。

[阅读原文](https://arxiv.org/abs/2610.41260)

## 内容

arXiv:2610.41260v1 Announce Type: new
Abstract: Existing sketch generation methods often rely on image guidance and are largely limited to individual objects or simplified scenes, leaving text-guided complex scene sketching underexplored. We present SketchDirector, an agentic framework that mimics the human sketching workflow for automatic multi-concept scene sketching. Given a scene-level text prompt, SketchDirector first employs a large language model~(LLM) to decompose the scene into multiple draft assets, where each is represented by a set of B\'ezier curves. Then, an agentic reasoning loop iteratively plans and executes their spatial arrangement, guided by self-evolving memory. Finally, a detail refinement module leverages diffusion priors to enhance sketch quality while preserving geometric structure. To support future research and applications in multi-concept scene sketch generation, we further introduce the \textit{MCSketch8K} dataset, comprising editable vector assets, compositional layouts, and object-level manipulation annotations. Extensive experiments show that SketchDirector outperforms state-of-the-art baselines in semantic and compositional quality while effectively preserving overall contour organization during refinement. The project page is: \href{https://yiki77.github.io/SketchDirector/}{https://yiki77.github.io/SketchDirector/}.
