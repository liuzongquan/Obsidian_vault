---
title: "Pros4D: Modeling Evolving 4D Worlds in Latent Space for Dynamic Spatial Reasoning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19803"
tags: ["Pros4D", "4D潜在世界", "动态空间推理"]
---

# Pros4D: Modeling Evolving 4D Worlds in Latent Space for Dynamic Spatial Reasoning

提出Pros4D，在潜在空间压缩观测动态并自回归预测未来状态；八类动态空间推理任务上一致优于强基线。

[阅读原文](https://arxiv.org/abs/2611.19803)

## 内容

arXiv:2611.19803v3 Announce Type: replace
Abstract: Dynamic spatial reasoning from monocular video enables vision-language models (VLMs) to understand how 3D environments evolve over time, supporting physical world understanding and embodied intelligence. Existing efforts primarily address observed-dynamics understanding, whereas agents in dynamic environments also require future-dynamics prediction beyond the observation boundary. Moreover, external geometric processing and textual descriptions can increase inference complexity or lose information when representing continuous dynamics. These limitations motivate a shared internal state that preserves observed dynamics and remains predictive beyond the input video. Accordingly, we present Pros4D, a framework for modeling evolving 4D worlds in latent space that unifies retrospective understanding of observed-dynamics with prospective reasoning for future-dynamics prediction. Specifically, Pros4D-Engine derives geometry-grounded supervision and constructs paired examples for both tasks, while Pros4D-Bench evaluates them across eight spatial task categories spanning dynamic cameras, objects, and scenes. At the model level, Pros4D compresses observed dynamics into latent observed states and autoregressively rolls them forward into latent future states. 4D Latent Alignment (4DLA) grounds these states through complementary visual-semantic and geometric supervision, while joint language supervision connects them to task reasoning. Experiments across benchmarks show consistent improvements over strong baselines in both capabilities.
