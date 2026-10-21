---
title: "VISH-ASR: Viterbi-Guided Selection of Hotwords for Speech-LLM Contextual ASR"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27867"
tags: ["VISH", "热词选择", "CTC后验"]
---

# VISH-ASR: Viterbi-Guided Selection of Hotwords for Speech-LLM Contextual ASR

提出免训练热词预选框架VISH，基于CTC后验做共享前缀Viterbi搜索，Best-F1最高提升11.7%。

[阅读原文](https://arxiv.org/abs/2610.27867)

## 内容

arXiv:2610.27867v1 Announce Type: cross
Abstract: Prompt-based contextual ASR requires selecting a compact hotword subset from large dynamic inventories, yet existing pre-selection methods rely either on discrete ASR hypotheses that may discard acoustic evidence or on separately trained retrieval models. We propose Viterbi-guided Selection of Hotwords (VISH), a training-free, plug-and-play framework that directly verifies candidate-specific acoustic support over frame-level CTC posteriors. VISH formulates pre-selection as constrained posterior search; M-VISH makes large-list verification scalable through frame-synchronous shared-prefix Viterbi search with bounded top-K pruning, while Bi-MVISH exploits complementary backward evidence for robust verification. Across five benchmarks, M-VISH achieves up to 11.7% absolute improvement in Best-F1 over a strong learned-retrieval baseline and reduces candidate-search latency by 75.2% at 2,000 candidates relative to hypothesis-based filtering. These results demonstrate the effectiveness of posterior-level verification for accurate and scalable hotword pre-selection without additional model training.
