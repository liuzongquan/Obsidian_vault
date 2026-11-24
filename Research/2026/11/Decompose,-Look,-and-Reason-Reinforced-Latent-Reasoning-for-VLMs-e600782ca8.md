---
title: "Decompose, Look, and Reason: Reinforced Latent Reasoning for VLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.07518"
tags: ["DLR", "潜在推理", "VLM"]
---

# Decompose, Look, and Reason: Reinforced Latent Reasoning for VLMs

提出分解-观察-推理的强化潜在推理框架DLR，按前提抽取连续视觉潜在表示并引入球形高斯潜在策略，在视觉中心基准上优于多模态CoT基线。

[阅读原文](https://arxiv.org/abs/2604.07518)

## 内容

arXiv:2604.07518v3 Announce Type: replace
Abstract: Vision-Language Models often struggle with complex visual reasoning due to the visual information loss in textual CoT. Existing methods either add the cost of tool calls or rely on localized patch-based embeddings that are insufficient to extract semantics in multi-step reasoning. We propose "Decompose, Look, and Reason" (DLR), a reinforced latent reasoning framework that dynamically decomposes queries into textual premises, extracts premise-conditioned continuous visual latents, and deduces answers through grounded rationales. We introduce a three-stage training pipeline and propose a novel Spherical Gaussian Latent Policy, to enable effective exploration in the latent space. Extensive experiments on vision-centric benchmarks show that DLR consistently outperforms strong baselines, including text-only, interleaved multimodal CoT, and latent reasoning methods, while providing superior stepwise interpretability.
