---
title: "Selecting Meaningful Images: The Importance of Global and Local Visual Cues in EQA"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05580"
tags: ["EQA", "帧选择", "视觉线索"]
---

# Selecting Meaningful Images: The Importance of Global and Local Visual Cues in EQA

提出结合全局场景嵌入与物体级线索的EQA帧选择预处理，在OpenEQA基准上LLM-Match达70.8%，提升15.5个百分点。

[阅读原文](https://arxiv.org/abs/2612.05580)

## 内容

arXiv:2612.05580v1 Announce Type: cross
Abstract: Embodied Question Answering (EQA) challenges agents to explore an environment and select relevant visual information to answer questions posed in natural language. Current EQA systems predominantly use Vision-Language Models (VLMs) to handle perception, language understanding, and action, making it difficult to assess their capabilities in each individual dimension. In this work, we present a novel preprocessing step that focuses specifically on the vision-language integration problem, independent of action or navigation. Our method leverages global scene embeddings and grounded object centric features to identify relevant frames. To improve object-level grounding, we use a large language model (LLM) to extract explicitly stated and contextually implied objects. Evaluated on the OpenEQA EM-EQA benchmark, using both global and local visual cues achieves an average LLM-Match score of 70.8%, improving the state of the art by 15.5 percentage points. By reducing the number of frames processed, our approach increases correctness, reduces computational cost and improves explainability of decisions. Code and prompt template are available here: https://github.com/vleerman/eqa-frame-selection.
