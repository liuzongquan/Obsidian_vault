---
title: "Context-Aware Autoregressive Image Generation for Emerging Reasoning Properties"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06838"
tags: ["自回归图像生成", "上下文感知", "生成顺序"]
---

# Context-Aware Autoregressive Image Generation for Emerging Reasoning Properties

提出上下文感知自回归生成框架，动态决定下一token位置，提升结构鲁棒性并呈现推理特性。

[阅读原文](https://arxiv.org/abs/2611.06838)

## 内容

arXiv:2611.06838v1 Announce Type: new
Abstract: Autoregressive image generation has recently emerged as a competitive visual generation paradigm, yet its generation order is often predefined or heuristic, such as next-patch prediction, random-order prediction, or one-step generation for specific scales. We observe that these strategies can cause models to overlook important structural dependencies in images, thereby limiting both structural robustness and reasoning capability. In this work, we propose a context-aware autoregressive generation framework, where the model dynamically determines the next token location based on global context and current local information. Rather than following a fixed or random order, our method allows the generation process to adapt to image structure and semantic dependencies. Extensive experiments show that context-aware generation significantly improves structural robustness across different image AR paradigms, including masked autoregressive and scale-wise autoregressive models. Beyond quantitative improvements, we further observe emerging reasoning properties: the model can better understand complex semantic instructions and generate images that more faithfully follow the given guidance. These findings suggest that generation order is a critical yet underexplored factor in image autoregressive modeling, and that context-aware decoding can unlock stronger reasoning-aware visual generation capabilities. Code is available at https://github.com/Hpesojyjx/Saccades-AR.
