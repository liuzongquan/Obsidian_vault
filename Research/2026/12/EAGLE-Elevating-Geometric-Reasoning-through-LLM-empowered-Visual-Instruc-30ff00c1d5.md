---
title: "EAGLE: Elevating Geometric Reasoning through LLM-empowered Visual Instruction Tuning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2408.11397"
tags: ["EAGLE", "几何推理", "视觉指令微调"]
---

# EAGLE: Elevating Geometric Reasoning through LLM-empowered Visual Instruction Tuning

提出面向几何推理的由粗到细视觉适配框架EAGLE，先用图文数据做几何知识注入再用思维链解做视觉细化监督，四个基准上验证有效性。

[阅读原文](https://arxiv.org/abs/2408.11397)

## 内容

arXiv:2408.11397v3 Announce Type: replace
Abstract: Multi-modal Large Language Models (MLLMs) have advanced greatly in general tasks. However, they still face challenges in geometric reasoning, a task that requires synergistic integration of visual recognition proficiency and complex reasoning strength. Existing MLLMs prioritize optimizing the LLM backbone to enhance problem-solving capabilities, while rarely emphasizing improvements in discerning visual elements. However, we observe that MLLMs suffer from severe visual perception deficiencies in geometric domains, including inaccurate geometric comprehension and severe visual hallucinations, which constrain their reasoning performance. To address this issue, we revisit geometric reasoning through a visual-centric lens that highlights the role of visual perception. To achieve this, we propose EAGLE, a coarse-to-fine visual adaptation framework for geometric reasoning that progressively adapts the visual pathway to geometric perception. Specifically, given the substantial disparity between geometric diagrams and natural images, we first introduce Geometric Knowledge Injection. This process explores fundamental knowledge from diagram-caption data to enhance recognition capabilities and improve geometry-language alignments. Then, recognizing that different elements contribute unequally in the reasoning process, we introduce Geometric Knowledge Refinement. This stage leverages LLM-driven chain-of-thought solutions to provide additional reasoning supervision for visual refinement, fostering a synergistic interplay between visual comprehension and geometric reasoning. Finally, we develop EAGLE, a geometry expert with improved perception and reasoning capabilities. Extensive experiments demonstrate its effectiveness on four popular benchmarks.
