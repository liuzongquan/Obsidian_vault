---
title: "StepJEPA: Step-Level Joint-Embedding Prediction as a Paradigm for Latent Reasoning in Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40377"
tags: ["StepJEPA", "潜空间推理", "JEPA"]
---

# StepJEPA: Step-Level Joint-Embedding Prediction as a Paradigm for Latent Reasoning in Language Models

提出StepJEPA，用联合嵌入预测目标在表示空间监督步骤转移，在ProntoQA和深度外推上优于潜推理基线。

[阅读原文](https://arxiv.org/abs/2611.40377)

## 内容

arXiv:2611.40377v1 Announce Type: new
Abstract: Chain-of-thought (CoT) improves reasoning by externalizing intermediate work into text, yet ties computation to noisy token-by-token generation. Existing latent-reasoning paradigms replace written tokens via indirect language-modeling supervision, single-anchor distillation, recurrent-depth looping, token-space step decoding, or two-stage compression, yet lack a single-stage representation-space objective directly supervising step-to-step logical transitions. We propose StepJEPA, which encodes logical steps into compact latent blocks and trains one shared autoregressive transformer with a Joint-Embedding Predictive Architecture (JEPA) transition loss, collapse regularization, joint step decoding, and adaptive halting. Forecasting the next logical state directly in representation space reduces token-selection noise, adapts depth to difficulty, and learns transferable dynamics. Across 19M--164M strictly causal autoregressive models, StepJEPA solves deductive reasoning (ProntoQA) from random initialization, where prior baselines remain at chance, extrapolates beyond training depth where matched No-JEPA and fixed-budget latent methods collapse, and stays competitive on pretrained 124M GPT-2 GSM8k while pulling far ahead of fixed-budget latent baselines on out-of-distribution depth extrapolation and multi-hop graph and DAG reasoning.
