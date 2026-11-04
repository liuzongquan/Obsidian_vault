---
title: "TEMPO: Time Series Understanding via Discrete Tokenization"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04482"
tags: ["TEMPO", "离散分词", "时序理解"]
---

# TEMPO: Time Series Understanding via Discrete Tokenization

用有限标量量化扩展LLM词表接入时序信号，Qwen3-4B骨干在活动识别、睡眠分期与故障诊断取得高macro-F1。

[阅读原文](https://arxiv.org/abs/2611.04482)

## 内容

arXiv:2611.04482v1 Announce Type: new
Abstract: Time-series interpretation often requires both numerical observations and textual context. Integrating these inputs into a pretrained language model raises a representation question: how should a signal enter the model's token sequence? We present TEMPO, which extends an LLM's vocabulary with discrete codes from a context-aware Transformer tokenizer using finite scalar quantization. A frozen tokenizer maps four-step patches to a 625-code vocabulary; signal tokens, scale statistics, and text are then processed by the LLM's existing self-attention layers. Adaptation updates the new token embeddings and DoRA adapters. With a Qwen3-4B backbone and task-specific fine-tuning, TEMPO achieves macro-F1 scores of 89.0% on activity recognition, 85.0% on sleep staging, and 86.0% on bearing-fault diagnosis. Time-series question answering and qualitative bearing-diagnosis examples further illustrate how this interface combines signal representations with textual context. Together, these results demonstrate the utility of discrete vocabulary extension for time-series understanding.
