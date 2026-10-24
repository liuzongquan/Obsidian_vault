---
title: "A Systematic Comparison of Search Space Complexity and Efficiency for Time-Synchronous End-to-End ASR Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-10-24T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31259"
tags: ["ASR搜索", "CTC", "神经转录器"]
---

# A Systematic Comparison of Search Space Complexity and Efficiency for Time-Synchronous End-to-End ASR Models

论文比较 CTC 与神经转录器在不同剪枝和语言模型配置下的搜索空间复杂度与效率。

[阅读原文](https://arxiv.org/abs/2610.31259)

## 内容

arXiv:2610.31259v1 Announce Type: new
Abstract: Search is a central component of Automatic Speech Recognition (ASR) systems and has been deeply investigated for classical ASR modeling based on Hidden Markov Models (HMMs). However, in work on current sequence-to-sequence ASR architectures it is often simplified to a small fixed-size beam search without external Language Model (LM). In this work, we present a comparative analysis of search space complexity and efficiency for Connectionist Temporal Classification (CTC) and neural transducer models under different pruning strategies and LM configurations. We show that these end-to-end (E2E) models work with a small search space most of the time but exhibit large temporary peaks in hypothesis count during periods of uncertainty. Score-based pruning dynamically adapts the search to model uncertainty, leading to a significantly lower Real-Time Factor (RTF). Our results highlight the limitations of search with low fixed-size beam pruning and provide practical guidelines for efficient search in E2E ASR.
