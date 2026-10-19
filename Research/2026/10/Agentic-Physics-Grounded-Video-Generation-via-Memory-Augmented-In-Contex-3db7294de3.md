---
title: "Agentic Physics-Grounded Video Generation via Memory-Augmented In-Context Reasoning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23677"
tags: ["PhysRepair", "视频修复", "物理一致性"]
---

# Agentic Physics-Grounded Video Generation via Memory-Augmented In-Context Reasoning

提出智能体框架PhysRepair，按生成-诊断-修复流程定位首个失效物理状态并局部重生成，在Physics-IQ Verified提升物理合理性。

[阅读原文](https://arxiv.org/abs/2610.23677)

## 内容

arXiv:2610.23677v1 Announce Type: new
Abstract: Physical plausibility is essential for realistic video generation. Existing methods impose physical guidance before synthesis via simulations or refined prompts, but this can limit dynamic diversity, miss errors that emerge only after generation, and require repeated regeneration when inconsistencies remain. We therefore study a generate-diagnose-repair paradigm that preserves the original generation capability and selectively repairs physical inconsistencies afterward, raising two key questions: what to repair and how to repair? To address them, we introduce PhysRepair, an agentic video generation framework that combines causal reasoning over the observed physical failure with prior repair experience to enable localized and adaptive correction. Specifically, Spatiotemporal Causal Constraints identify the first invalid physical state and its causally affected states, producing a repair specification that guides physically plausible local regeneration while preserving unaffected content. Experience-augmented In-context Learning combines the ongoing repair context with relevant experience from previous repairs, allowing the agent to adapt its repair decisions across diverse physical failures and accumulate completed trajectories for future cases. Experiments on Physics-IQ Verified across solid mechanics, fluid dynamics, optics, thermodynamics, and magnetism demonstrate that PhysRepair consistently improves the physical plausibility of generated videos over existing methods. Our project page is available at https://xxkkxxx.github.io/PhysRepair-Website/.
