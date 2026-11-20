---
title: "Persistent Sparse Autoencoders: Learning Feature-Specific Timescales in Language Model Representations"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.17117"
tags: ["Persistent SAEs", "持久特征", "提示注入监控"]
---

# Persistent Sparse Autoencoders: Learning Feature-Specific Timescales in Language Model Representations

为每个稀疏自编码器特征学习持久系数以形成不同时间尺度，慢特征可长期保留注入信号并影响监控判断。

[阅读原文](https://arxiv.org/abs/2607.17117)

## 内容

arXiv:2607.17117v3 Announce Type: replace-cross
Abstract: Sparse autoencoders (SAEs) decompose language model activations into sparse features, yet these models traditionally encode each token independently, failing to expose information that persists across a sequence. We first show that temporal persistence can naturally emerge in standard SAE features: after a feature activates, the hidden state remains aligned with its direction, and past activations reduce the reconstruction error of later hidden states. How long this lasts varies widely across features. We therefore introduce Persistent Sparse Autoencoders (Persistent SAEs), an extension of standard SAEs that learns a persistence coefficient for each feature, allowing feature-specific timescales to emerge from reconstruction. Our experiments show that Persistent SAEs retain competitive reconstruction quality while learning a spectrum of timescales: short-timescale (fast) features remain locally interpretable, whereas long-timescale (slow) features accumulate higher-level contextual information. Moreover, we show in a prompt-injection monitoring case study that slow features retain injection signals over long contexts and causally affect monitor judgements. These results suggest that Persistent SAEs offer new opportunities for interpreting and monitoring language models via persistent features.
