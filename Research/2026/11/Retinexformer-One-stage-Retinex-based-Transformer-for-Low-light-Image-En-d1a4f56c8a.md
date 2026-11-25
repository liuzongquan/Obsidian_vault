---
title: "Retinexformer: One-stage Retinex-based Transformer for Low-light Image Enhancement"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2303.06705"
tags: ["Retinexformer", "低光照增强", "光照引导Transformer"]
---

# Retinexformer: One-stage Retinex-based Transformer for Low-light Image Enhancement

提出单阶段Retinex框架ORF与光照引导Transformer，在13个低光照增强基准上显著优于SOTA。

[阅读原文](https://arxiv.org/abs/2303.06705)

## 内容

arXiv:2303.06705v5 Announce Type: replace
Abstract: When enhancing low-light images, many deep learning algorithms are based on the Retinex theory. However, the Retinex model does not consider the corruptions hidden in the dark or introduced by the light-up process. Besides, these methods usually require a tedious multi-stage training pipeline and rely on convolutional neural networks, showing limitations in capturing long-range dependencies. In this paper, we formulate a simple yet principled One-stage Retinex-based Framework (ORF). ORF first estimates the illumination information to light up the low-light image and then restores the corruption to produce the enhanced image. We design an Illumination-Guided Transformer (IGT) that utilizes illumination representations to direct the modeling of non-local interactions of regions with different lighting conditions. By plugging IGT into ORF, we obtain our algorithm, Retinexformer. Comprehensive quantitative and qualitative experiments demonstrate that our Retinexformer significantly outperforms state-of-the-art methods on thirteen benchmarks. The user study and application on low-light object detection also reveal the latent practical values of our method. Code, models, and results are available at https://github.com/caiyuanhao1998/Retinexformer . Our project page at https://caiyuanhao1998.github.io/project/Retinexformer/ shows more visual results. An online Gradio demo is available on Hugging Face at https://huggingface.co/spaces/CaiYuanhao/Retinexformer
