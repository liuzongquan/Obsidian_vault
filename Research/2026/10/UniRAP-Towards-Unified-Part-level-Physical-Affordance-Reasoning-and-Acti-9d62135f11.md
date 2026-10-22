---
title: "UniRAP: Towards Unified Part-level Physical Affordance Reasoning and Actionable Perception"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29768"
tags: ["UniRAP", "部件可供性", "交互位姿"]
---

# UniRAP: Towards Unified Part-level Physical Affordance Reasoning and Actionable Perception

提出统一模型UniRAP，联合物体检测、部件级可供性分割与4自由度交互位姿估计，并采用课程式迁移训练。

[阅读原文](https://arxiv.org/abs/2610.29768)

## 内容

arXiv:2610.29768v1 Announce Type: new
Abstract: Vision-language perception has achieved impressive progress in aligning natural language with visual observations, yet grounding high-level semantics into part-level physical interaction remains challenging. To address this gap, we propose UniRAP, a unified model for inferring part-level physical affordances and mapping language instructions to actionable geometric representations. UniRAP formulates this problem as a conditional multimodal generation task, integrating visual inputs, textual instructions, and optional prompts into a shared spatiotemporal representation space through a unified interface token mechanism. To predict executable contact geometry, we introduce a Unified Affordance Decoder (UAD), which jointly performs object detection, part-level affordance segmentation, and 4-DoF interaction pose estimation by leveraging intermediate segmentation features. In addition, we propose a curriculum-based transfer training strategy that progressively adapts the model from general visual parsing to interaction-aware perception, improving data efficiency under limited textual annotations. Experiments show that UniRAP achieves state-of-the-art performance on referring expression segmentation, affordance grounding, and interaction pose estimation, while maintaining strong spatiotemporal consistency in dynamic video scenarios. These results demonstrate the effectiveness of UniRAP as a unified perception framework for language-guided physical manipulation.
