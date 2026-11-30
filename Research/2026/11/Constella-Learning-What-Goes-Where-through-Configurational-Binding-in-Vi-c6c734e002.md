---
title: "Constella:Learning What Goes Where through Configurational Binding in Vision-Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36163"
tags: ["Constella", "空间推理", "视觉语言模型"]
---

# Constella:Learning What Goes Where through Configurational Binding in Vision-Language Models

提出Constella后训练框架，通过配置绑定增强视觉语言模型的空间推理。

[阅读原文](https://arxiv.org/abs/2611.36163)

## 内容

arXiv:2611.36163v1 Announce Type: cross
Abstract: Vision-Language Models (VLMs) excel at visual understanding, but still struggle to reason reliably about spatial relationships. Models may capture relevant visual cues while failing to organize them into a coherent spatial representation, limiting their ability to reason reliably about spatial structure. To address this, we propose Constella, a post-training framework that strengthens spatial reasoning through configurational binding. Constella first constructs a privileged teacher context with a joint spatial view and correspondence-aware attention, which organizes local object evidence within a shared spatial frame. It then transfers this capability to the student through on-policy self-distillation, enabling the model to internalize the enhanced spatial reasoning while requiring only the original image at inference. To preserve general capabilities during spatial adaptation, we further introduce gradient decomposition to reduce interference between spatial learning and general capability retention. Finally, we present FineBind, a benchmark tailored for evaluating object-location association and global spatial configurations. Extensive experiments show that Constella consistently outperforms strong baselines across multiple spatial benchmarks with robust out-of-distribution generalization across diverse scenes.
