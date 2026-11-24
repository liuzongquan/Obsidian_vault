---
title: "From Context to Canvas: Benchmark Dataset and Verify-then-Route Framework for Multi-Subject Reference-Based Image Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.15867"
tags: ["Context2Canvas", "多主体生成", "CogCanvas"]
---

# From Context to Canvas: Benchmark Dataset and Verify-then-Route Framework for Multi-Subject Reference-Based Image Generation

发布多主体参考图生成基准CogCanvas，并提出免训练先验证后路由的多智能体生成框架，属性绑定分数为最强基线2.5倍。

[阅读原文](https://arxiv.org/abs/2606.15867)

## 内容

arXiv:2606.15867v5 Announce Type: replace
Abstract: Personalized image generation should compose several people, each with the right objects and outfits, in a specified scene, yet current generators collapse as references are added and existing benchmarks do not capture this degradation. We introduce CogCanvas, a benchmark of 1,361 compositional prompts with 2--5 subjects, 1,952 curated references (100 people, 115 objects and fashion items, 29 scenes), and graphs specifying interactions and spatial relations. It adds two metrics: BG-Sim for background fidelity outside foreground regions, and Attr-VQA for person--item binding, with 76.5% agreement with human majority judgments. We also propose Context2Canvas, a training-free multi-agent framework built on a verify-then-route principle: agents verify a layout against a hierarchical scene graph, and its masks then route each reference to its own region in a two-phase renderer that grounds references independently before refining them jointly. Context2Canvas achieves 2.5x the attribute-binding score of the strongest published baseline, with larger gains as the subject count increases. Project page: https://longbaocoder2.github.io/cogcanvas
