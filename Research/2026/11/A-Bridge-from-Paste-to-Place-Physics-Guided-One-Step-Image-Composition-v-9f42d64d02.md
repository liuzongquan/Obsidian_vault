---
title: "A Bridge from Paste to Place: Physics-Guided One-Step Image Composition via Object-Scene Interaction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09387"
tags: ["Paste2Place", "图像合成", "物理引导"]
---

# A Bridge from Paste to Place: Physics-Guided One-Step Image Composition via Object-Scene Interaction

提出物理引导单步流模型Paste2Place，实现粘贴到自然放置的图像合成并构建8.6万训练对。

[阅读原文](https://arxiv.org/abs/2611.09387)

## 内容

arXiv:2611.09387v1 Announce Type: new
Abstract: Realistic image composition must make a pasted object appear naturally present in a scene while preserving the fine details of both foreground and background. Reference-based insertion methods can change object pose and appearance, while foreground harmonization methods and shadow-specific synthesis methods each address only part of this task. An efficient, unified solution to this task remains an open challenge. We introduce Paste2Place, an end-to-end, physics-guided flow-based model that learns a direct, one-step latent bridge from pasted inputs to realistic composites, guided by explicit albedo-shading-residual decomposition and recomposition within the model. To support model training and evaluation, we develop a Blender rendering and validation pipeline to generate paired composites with physical annotations, and construct real-scene pairs from open-source object-removal data. This effort yields 86,273 training pairs and a 1,500-example benchmark. Extensive qualitative and quantitative experiments demonstrate that Paste2Place achieves substantial advantages in image composition quality and inference speed. Overall, our work provides a clear task definition and an effective solution for image composition, and fills a gap in large-scale, high-quality datasets and benchmarks for training and evaluating image composition.
