---
title: "Evaluating Cultural Knowledge Editing in Vision-Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.39602"
tags: ["CulturalBind", "文化知识编辑", "VLM"]
---

# Evaluating Cultural Knowledge Editing in Vision-Language Models

发布CulturalBind基准含3.2K图像与1K概念，发现VLM文本与视觉文化知识解耦，现有知识编辑方法跨模态迁移性差。

[阅读原文](https://arxiv.org/abs/2610.39602)

## 内容

arXiv:2610.39602v1 Announce Type: cross
Abstract: Current Vision-Language Models (VLMs) frequently fail to recognize culture-specific concepts, especially from underrepresented regions. Effectively injecting this long-tail knowledge into existing models remains a challenge. In this work, we investigate knowledge editing as a targeted alternative by introducing CulturalBind, a benchmark comprising 3.2K images of 1K concepts from 6 domains, designed to evaluate culture-aware cross-modal knowledge as well as concept-level knowledge editing in VLMs. Pre-edit evaluation reveals that textual and visual knowledge is decoupled: models often demonstrate text-based knowledge of cultural concepts but fail to identify them from images. We then evaluate editing methods in single and sequential scenarios. Although current methods successfully correct individual visual recognition errors, they exhibit low cross-modal portability, failing to integrate edits into the model's broader parametric knowledge. Furthermore, performance degrades rapidly under sequential editing, highlighting the need for comprehensive adaptation approaches that better consolidate multimodal knowledge over time.
