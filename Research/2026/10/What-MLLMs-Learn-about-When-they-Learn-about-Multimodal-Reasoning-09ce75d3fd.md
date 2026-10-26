---
title: "What MLLMs Learn about When they Learn about Multimodal Reasoning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2510.01719"
tags: ["MathLens", "多模态推理", "能力分解"]
---

# What MLLMs Learn about When they Learn about Multimodal Reasoning

发布MathLens几何基准，将多模态推理拆成感知、推理与多模态特有成分评估。

[阅读原文](https://arxiv.org/abs/2510.01719)

## 内容

arXiv:2510.01719v5 Announce Type: replace
Abstract: Evaluation of multimodal reasoning models is typically reduced to a single accuracy score, implicitly treating reasoning as a unitary capability. We introduce MathLens, a benchmark of textbook-style geometry problems that exposes this assumption by operationally decomposing performance into perception, reasoning, and multimodal-specific components. Each problem is derived from a symbolic specification and accompanied by visual diagrams, text-only variants, multimodal questions, and targeted perceptual probes, enabling controlled measurement of each component. Using this decomposition, we show that common training strategies are associated with systematically different capability profiles that are invisible under aggregate accuracy. Across the models we study, reinforcement learning primarily improves perceptual grounding and robustness to diagram variation, while our analysis suggests that textual SFT yields gains through reflective reasoning. In contrast, as perception and reasoning improve, a growing fraction of remaining errors fall outside these components and are categorized as multimodal-specific. These results suggest that apparent progress in multimodal reasoning reflects shifting balances among subskills rather than uniform advancement, motivating evaluation beyond scalar accuracy.
