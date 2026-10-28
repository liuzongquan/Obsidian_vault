---
title: "Denoising Hierarchical Representations: Joint Continuous Diffusion for Language Modeling"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 86
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.08738"
tags: ["H-CDLM", "连续扩散", "语言建模"]
---

# Denoising Hierarchical Representations: Joint Continuous Diffusion for Language Modeling

提出分层连续扩散语言模型H-CDLM，联合扩散token与聚类表示，LM1B/OWT和GSM8K指标提升。

[阅读原文](https://arxiv.org/abs/2610.08738)

## 内容

arXiv:2610.08738v2 Announce Type: replace
Abstract: Diffusion Language Models (DLMs) hold the promise of order-agnostic, parallel text generation. Recently, continuous diffusion and flow matching models have seen substantial gains, driven by carefully crafted token representations and diffusion/flow spaces. In this work, we introduce Hierarchical Continuous Diffusion Language Models (H-CDLMs), a simple framework that further improves continuous DLMs with minimal compute and parameter overhead. Drawing on the discrete DLM and continuous image diffusion literature on joint diffusion, we diffuse multiple modalities in parallel. These modalities represent tokens at different semantic granularities: in our instantiation, the tokens themselves and coarser clusters obtained by clustering pretrained token embeddings. We propose a general setup that allows per-modality samplers and schedules to enhance the interplay between modalities. Applied to CoBit, this yields H-CoBit, which delivers large empirical gains across benchmarks. At dataset entropy, H-CoBit improves MAUVE and reaches a generative perplexity (GenPPL) of 49.4 on LM1B and 50.4 on OWT, improving on the baseline by 24.2 and 20.7 points and surpassing even discrete DLMs of comparable size. On GSM8K, it reaches 27.4% accuracy, outperforming prior continuous diffusion and flow-based models. We further apply H-CDLM to the flow matching model FLM, obtaining consistent gains with H-FLM and demonstrating that the framework generalizes across continuous generative paradigms. Our code will be made publicly available at https://github.com/matol-16/HCDLM.git .
