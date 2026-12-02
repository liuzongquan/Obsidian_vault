---
title: "Recognition Gains, Compositional Gaps: Rethinking Spatial Reasoning in Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00896"
tags: ["SpaReCo", "空间推理", "VLM评测"]
---

# Recognition Gains, Compositional Gaps: Rethinking Spatial Reasoning in Vision-Language Models

提出SpaReCo基准，用共享视觉输入配对属性识别与组合判断，发现识别进步未带来一致的组合推理提升。

[阅读原文](https://arxiv.org/abs/2612.00896)

## 内容

arXiv:2612.00896v1 Announce Type: new
Abstract: Spatial reasoning requires vision-language models to recognize spatial attributes and coordinate them to satisfy multiple constraints. However, individual-task accuracy offers limited insight into the relationship between recognition and composition, or whether recognition gains translate into better compositional reasoning. We introduce SpaReCo-Bench (Spatial Recognition and Composition), which organizes 14 tasks and 24,992 test questions around shared visual inputs to systematically evaluate spatial recognition and composition. The benchmark pairs attribute and joint-state judgments on the same views, varies target requirements within fixed candidate galleries, and specifies identical transformations through verbal instructions and demonstrations on other objects to test attribute composition, condition following, and transformation transfer. Evaluation of general-purpose and spatially tuned models reveals a disconnect between recognition and composition: correct attribute judgments can accompany incorrect joint answers, and correct object identification can coexist with state selections that violate the requirements. Spatial training corrects some compositional errors, but improvements in attribute recognition do not consistently yield correct joint judgments. By evaluating related answers on the same instances, SpaReCo-Bench exposes constraint violations hidden by individual-task accuracy and characterizes the gap between recognition gains and compositional success. Benchmark, dataset, and code will be available.
