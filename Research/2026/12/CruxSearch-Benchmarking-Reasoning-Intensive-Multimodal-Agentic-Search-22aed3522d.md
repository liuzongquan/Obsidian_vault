---
title: "CruxSearch: Benchmarking Reasoning-Intensive Multimodal Agentic Search"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02042"
tags: ["CruxSearch", "多模态搜索", "推理基准"]
---

# CruxSearch: Benchmarking Reasoning-Intensive Multimodal Agentic Search

论文推出 CruxSearch 基准，含 223 个推理密集多模态搜索任务，最佳模型 Claude-Opus-5.5 仅 62.78%。

[阅读原文](https://arxiv.org/abs/2612.02042)

## 内容

arXiv:2612.02042v2 Announce Type: replace
Abstract: Multimodal search agents gather evidence from the open web and reason over incomplete observations. While recent benchmarks heavily involve image retrieval and inspection, visual evidence often serves as a superficial component rather than a driver for compositional or cross-modal validation reasoning. As a result, agents can succeed without intensive reasoning, leaving intermediate inference untested. To bridge this gap, we introduce CruxSearch, a benchmark of 223 tasks featuring a Reasoning-in-the-Loop design that demands intensive reasoning throughout the search process. The benchmark spans four task families: Correction, Reduction, Clue Unification, and X-View Closure. These tasks respectively involve correcting factual image edits through web-based verification, narrowing candidate sets via visual constraints, connecting independent clues through shared entities or events, and aligning complementary views. Experiments across 19 proprietary and open-source models show that current agents remain far from solving reasoning-intensive multimodal search, with even the top-performing Claude-Opus-5.5 achieving only 62.78% accuracy. These results underscore persistent challenges in iterative visual seeking, candidate refinement, and cross-modal verification.
