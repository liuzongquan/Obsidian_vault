---
title: "A Hybrid RAG Framework for Deceptive Review Detection: Integrating RoBERTa-LoRA, FAISS-Based Retrieval, and LLM Reasoning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24049"
tags: ["RoBERTa-LoRA", "FAISS检索", "虚假评论"]
---

# A Hybrid RAG Framework for Deceptive Review Detection: Integrating RoBERTa-LoRA, FAISS-Based Retrieval, and LLM Reasoning

提出RoBERTa-LoRA加FAISS检索与LLM推理的RAG框架检测虚假评论，跨域F1达0.90，优于OpenAI Detector的0.82。

[阅读原文](https://arxiv.org/abs/2611.24049)

## 内容

arXiv:2611.24049v1 Announce Type: new
Abstract: The growth of deceptive online opinions poses a critical risk of misinformation and fraud. This paper proposes a Retrieval-Augmented Generation (RAG) system to automatically distinguish spam reviews. The architecture integrates RoBERTa with Low-Rank Adaptation (LoRA) classification, FAISS semantic vector retrieval, and a Large Language Model (LLM) for final reasoning. The system was evaluated across balanced and severely imbalanced real-world scenarios. Results demonstrate that five epochs of fine-tuning enable robust domain transfer, achieving an F1-score of 0.90 in cross-domain evaluation, outperforming baselines (OpenAI Detector,F1 = 0.82) and demonstrating competitive performance against specialized in-domain SOTA models (fakeRoBERTa,F1 = 0.97). The proposed architecture provides evidence-backed explainability and statistically significant precision gains while maintaining comparable overall detection performance.
