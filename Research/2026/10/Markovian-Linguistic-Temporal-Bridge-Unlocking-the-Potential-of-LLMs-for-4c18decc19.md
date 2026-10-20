---
title: "Markovian Linguistic-Temporal Bridge: Unlocking the Potential of LLMs for Time Series Forecasting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2505.13175"
tags: ["MGSAA", "时间序列预测", "马尔可夫先验"]
---

# Markovian Linguistic-Temporal Bridge: Unlocking the Potential of LLMs for Time Series Forecasting

提出MGSAA，把LLM内部语言马尔可夫状态图迁移为时序结构先验做跨模态对齐，提升预测表现。

[阅读原文](https://arxiv.org/abs/2505.13175)

## 内容

arXiv:2505.13175v2 Announce Type: replace
Abstract: Adapting pretrained Large Language Models (LLMs) for time series forecasting primarily relies on token-level linguistic-temporal alignment, leading to the stacking of logically disjointed tokens as input. While empirically effective, these methods overlook a fundamental capability of LLMs: modeling linguistic logic and structure, rather than merely processing token features. To address this limitation, we propose the Markovian-Guided Structure-Aware Alignment (MGSAA). Our core contribution is a framework that transcends pointwise feature matching to achieve global structural isomorphism between the linguistic and temporal domains. Specifically, MGSAA distills latent evolutionary patterns of language within LLMs into a Markovian state transition graph, which is transferred as a structural prior to the time series domain. Under this prior, time series patches are decoded into latent states and then aligned via state-constrained cross-attention. Ultimately, MGSAA generates a token sequence topologically isomorphic to the LLM's inherent mental structure, reactivating its reasoning capabilities for forecasting. Comprehensive evaluations across multiple benchmarks demonstrate that MGSAA achieves state-of-the-art performance, providing an innovative solution for cross-modal alignment in LLM for time series forecasting. Code is available at https://github.com/sunzju/MGSAA.
