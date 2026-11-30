---
title: "Frequency-Aware Text-to-Motion Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35805"
tags: ["文本生成动作", "DCT频率", "扩散模型"]
---

# Frequency-Aware Text-to-Motion Generation

在骨骼潜空间扩散模型中引入DCT频率增强与频率注意力，改进文本到动作生成。

[阅读原文](https://arxiv.org/abs/2611.35805)

## 内容

arXiv:2611.35805v1 Announce Type: cross
Abstract: Diffusion-based generative models have achieved significant progress in 3D human motion generation, enabling the synthesis of increasingly realistic and semantically coherent motions from natural language descriptions. Human motion exhibits rich frequency characteristics: low-frequency components capture slowly varying global motion structures, while higher-frequency components encode rapid and fine-grained motion variations. However, existing approaches primarily operate on spatio-temporal representations, leaving these characteristics largely implicit, which may limit their ability to capture the dynamics and expressive variations of human motions. In this work, we introduce frequency information into a skeleton-structured latent diffusion framework at two stages. First, a DCT-based frequency enhancement module refines the frequency components of the skeletal-representation through learnable, body-part specific gains, shaping the latent space in which motion generation takes place. Second, a frequency attention mechanism enables the denoiser to relate temporal frequency components directly while generating in this latent space. Experiments on HumanML3D and KIT-ML demonstrate that our approach consistently improves generated motion quality over the baseline and achieves the best text-motion alignment results on HumanML3D among the other compared methods. Qualitative results further show that the proposed method better captures specific movement characteristics described by text, including rapid, pronounced motions and periodic transitions between poses. These findings highlight the potential of refining temporal frequency components to shape the latent space and exploiting them during diffusion denoising process for text-driven human motion generation.
