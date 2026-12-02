---
title: "Guiding Unified Multimodal Models to Generate Images from Long Prompts"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01985"
tags: ["CAPD", "长提示词", "文生图"]
---

# Guiding Unified Multimodal Models to Generate Images from Long Prompts

提出容量感知提示分解CAPD，依据早期token置信度拆解长提示，提升统一多模态模型的生图遵从度。

[阅读原文](https://arxiv.org/abs/2612.01985)

## 内容

arXiv:2612.01985v1 Announce Type: new
Abstract: Long prompts enable user control over content-rich image generation, but modern generators often fail to satisfy all requested constraints as prompt complexity increases. A common remedy is to decompose a complex prompt into simpler conditions, reducing the visual constraints to be realized in a single generation pass. However, by decomposing prompts without considering the generator's capacity, these methods cannot determine whether the resulting conditions are simple enough for reliable generation. The core challenge is that this capacity is difficult to quantify both theoretically, due to the lack of a clear mathematical definition, and practically, because its estimation requires repeated full-image generation followed by post-hoc evaluation. In this paper, based on extensive empirical and statistical analyses, we uncover two key properties: confidence in visual tokens indicates generation quality, and a short visual-token prefix largely constrains subsequent generation in Unified Multimodal Models (UMMs). Building on these findings, we propose Capacity-Aware Prompt Decomposition (CAPD), a training-free framework that uses early-token confidence to identify a capacity-compatible condition for decomposing long prompts, then combines this condition with the complete prompt through capacity-referenced residual guidance. Experiments across multiple long-prompt generation benchmarks show that CAPD consistently improves generation quality and prompt adherence, with comprehensive ablations validating the contribution of each component. These results establish capacity awareness as an effective principle for improving the reliability of long-prompt image generation.
