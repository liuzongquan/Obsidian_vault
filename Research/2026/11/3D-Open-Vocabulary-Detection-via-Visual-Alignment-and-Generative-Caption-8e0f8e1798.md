---
title: "3D Open-Vocabulary Detection via Visual Alignment and Generative Captions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26842"
tags: ["开放词表3D检测", "VLM蒸馏", "Waymo"]
---

# 3D Open-Vocabulary Detection via Visual Alignment and Generative Captions

结合对象级VLM蒸馏与MLLM生成描述的复合损失，在Waymo与nuScenes刷新3D开放词表检测SOTA。

[阅读原文](https://arxiv.org/abs/2611.26842)

## 内容

arXiv:2611.26842v1 Announce Type: new
Abstract: Open-vocabulary 3D object detection remains a significant challenge for outdoor scenes, with existing methods often struggling to effectively transfer the rich semantic knowledge from powerful 2D Vision-Language Models (VLMs) into a 3D context. We propose a novel, two-part framework for this task. First, we introduce a direct, object-level distillation method. We generate class-agnostic 3D proposals to source regions from the entire scene, without relying on any manual labels. We leverage a spatially-aware VLM to extract a semantic embedding from each proposal's projected 2D bounding box and supervise our 3D model to predict this embedding on a per-instance basis. Second, to enhance zero-shot capability and inject domain-specific information, we employ a powerful Multimodal Large Language Model (MLLM) as an image captioner to generate rich textual captions for each of these proposals. These captions are integrated into the training objective to directly align the 3D features with these rich semantics, creating a composite loss that combines direct feature distillation with caption-based semantic enrichment. Our experiments validate the effectiveness of our approach, establishing a new state of the art in 3D open-vocabulary detection on the Waymo Open Dataset and nuScenes.
