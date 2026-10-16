---
title: "HonestFace: Towards Honest Face Restoration with One-Step Diffusion Model"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2505.18469"
tags: ["HonestFace", "人脸修复", "一步扩散"]
---

# HonestFace: Towards Honest Face Restoration with One-Step Diffusion Model

提出HonestFace一步扩散人脸修复，结合身份嵌入与掩码对齐，提升保真度和纹理真实性。

[阅读原文](https://arxiv.org/abs/2505.18469)

## 内容

arXiv:2505.18469v3 Announce Type: replace
Abstract: Face restoration has achieved significant advancements through the years of development. However, maintaining high fidelity and authenticity while avoiding artifacts remains challenging, especially in extreme degradation scenarios. This highlights the need for models that are more ``honest'' in their reconstruction from low-quality inputs, accurately reflecting original characteristics. In this work, we propose HonestFace, a novel approach for honest face restoration with identity consistency and realistic textures. To achieve this, HonestFace incorporates several key components. First, we propose an identity embedder to effectively capture and preserve crucial identity features from both the low-quality input and multiple reference faces. Second, a masked face alignment method is presented to enhance fine-grained details and textural authenticity. Furthermore, we present a new real-world reference-based face restoration dataset, \textbf{MultiRefCeleb-Test}, with multiple high-quality references and low-quality inputs. Leveraging these contributions within a one-step diffusion model framework, HonestFace delivers excellent restoration results in terms of facial fidelity and realism. Experiments demonstrate that our approach surpasses state-of-the-art methods, achieving superior performance in both visual quality and quantitative assessments. The code and pre-trained models are available at https://github.com/jkwang28/HonestFace .
