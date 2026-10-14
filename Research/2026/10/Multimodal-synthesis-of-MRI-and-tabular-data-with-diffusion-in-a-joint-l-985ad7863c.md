---
title: "Multimodal synthesis of MRI and tabular data with diffusion in a joint latent space via cross-attention"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.06699"
tags: ["多模态扩散", "MRI合成", "联合潜在空间"]
---

# Multimodal synthesis of MRI and tabular data with diffusion in a joint latent space via cross-attention

提出跨注意力联合潜空间多模态潜在扩散模型，在德国国家队列1万多名参与者数据上联合合成MRI和表格临床数据，表格性能超过CTGAN。

[阅读原文](https://arxiv.org/abs/2605.06699)

## 内容

arXiv:2605.06699v2 Announce Type: replace-cross
Abstract: We propose a multimodal latent diffusion model that jointly synthesizes volumetric magnetic resonance imaging (MRI) and tabular clinical data within a shared latent space via cross-attention. This approach enables coherent joint representation learning of MRI and tabular modalities for generative modeling. Our model utilizes a variational autoencoder to fuse the two modalities before diffusion-based synthesis, allowing modality-appropriate reconstruction with separate decoders for MRI and tabular data. We evaluated the framework on data from the German National Cohort (NAKO Gesundheitsstudie), comprising over 10,000 participants with MRI scans and clinical tabular features such as age, sex, body measurements, and ethnicity. The generated MRI volumes exhibited anatomical plausibility and body composition consistent with the synthesized tabular attributes. Quantitative evaluation using Fr\'echet distance and precision-recall metrics confirmed high-fidelity image generation. In the tabular modality, our model outperformed CTGAN across standard evaluation metrics and achieved results comparable to TVAE, demonstrating competitive performance relative to established unimodal baselines. This work is, to our knowledge, the first to demonstrate the feasibility of jointly modeling MRI and mixed-type tabular data in a single latent diffusion framework, offering a proof-of-concept for generating coherent synthetic multimodal patient data and aligning with the broader goal of developing digital twins in healthcare.
