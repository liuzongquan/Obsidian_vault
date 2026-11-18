---
title: "Limite 1B - Violetto: Technical Report"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21646"
tags: ["Limite 1B", "AIME 2026", "数学推理"]
---

# Limite 1B - Violetto: Technical Report

发布1B参数数学推理模型Limite Violetto，AIME 2026达94.01%，以Apache 2.0开源权重。

[阅读原文](https://arxiv.org/abs/2611.21646)

## 内容

arXiv:2611.21646v1 Announce Type: new
Abstract: We present Limite 1B - Violetto, a one-billion-parameter model designed for high-throughput mathematical reasoning. Limite is trained from scratch on 237 billion tokens from a carefully curated, mathematics-centric corpus and supports context lengths of up to 131k tokens. Its architecture and training recipe were developed together to maximize reasoning capability while keeping training and inference costs low. Post-training combines knowledge distillation, targeted supervised fine-tuning, and RLVR on a curated curriculum. Limite achieves 94.01% on AIME 2026 and 74.25% on BeyondAIME, placing it among models many times its size on our evaluation suite. The model is deliberately only lightly instruction-tuned: it is intended primarily as a single-turn mathematical solver and as a fast, parallel component of larger systems, rather than as a general-purpose assistant. We release the model, its base and value checkpoints, and an optimized serving implementation under the Apache 2.0 license.
