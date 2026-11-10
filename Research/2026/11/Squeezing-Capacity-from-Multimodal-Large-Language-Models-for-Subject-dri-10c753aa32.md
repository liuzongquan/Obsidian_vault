---
title: "Squeezing Capacity from Multimodal Large Language Models for Subject-driven Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.26111"
tags: ["主体驱动生成", "MLLM", "DLA模块"]
---

# Squeezing Capacity from Multimodal Large Language Models for Subject-driven Generation

用MLLM联合编码文本与参考图，结合VAE身份条件与多阶段去噪，提升主体驱动生成。

[阅读原文](https://arxiv.org/abs/2605.26111)

## 内容

arXiv:2605.26111v2 Announce Type: replace-cross
Abstract: Subject-driven image generation aims to synthesize new images that preserve the identity of the given subject while following textual instructions. Existing approaches often encode text and reference images separately. This limits cross-modal reasoning abilities and causes copy-paste artifacts. Recent frameworks that connect multimodal models and diffusion models improve instruction following, but largely overlook identity preservation. To address these limitations, we condition diffusion models on Multimodal Large Language Models (MLLMs) that jointly encode text and reference images, and augment it with VAE-based identity conditioning. A novel Dual Layer Aggregation (DLA) module is designed to aggregate multi-level MLLM features for optimal conditioning, and a multi-stage denoising strategy is applied to progressively balance the semantic information from MLLM and fine-detail identity from VAE during inference. Extensive experiments demonstrate that our approach harmonizes multimodal understanding with identity preservation, mitigates copy-paste issues, and achieves superior performance regarding human preference on subject-driven image generation. Our project website is available at https://zsh2000.github.io/squeeze-mllm-subject-gen/.
