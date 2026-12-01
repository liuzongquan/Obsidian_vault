---
title: "Reasoning with Image Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.16409"
tags: ["ReImaGin", "视觉推理", "图像生成"]
---

# Reasoning with Image Generation

提出ReImaGin，把图像生成模型作为多模态LLM的灵活视觉推理工具，在六项视觉推理任务上最高提升24%。

[阅读原文](https://arxiv.org/abs/2609.16409)

## 内容

arXiv:2609.16409v2 Announce Type: replace
Abstract: Chain-of-thought reasoning has revolutionized natural language processing by enabling large language models (LLMs) to decompose problems into intermediate steps before answering. Yet confining reasoning to the textual domain presents limitations for tasks requiring direct manipulation of visual representations. Recent efforts augment multimodal LLMs with external visual expert tools such as depth estimation or object detection modules, but these remain fundamentally limited by their reliance on narrow, rigid operations that cannot flexibly generate or transform visual content. We propose ReImaGin, which leverages image generation models as a flexible visual reasoning mechanism for multimodal LLMs: unlike fixed-function tools, they accept natural language commands and can perform open-ended visual operations, like removing an occlusion or generating a floorplan from multiple disjoint views of a room. Across six diverse visual reasoning tasks including multi-view spatial reasoning and collision prediction, ReImaGin consistently outperforms both text-only reasoning and specialist vision-tool baselines, with gains of up to 24\%, demonstrating the advantage of flexible, generative visual reasoning.
