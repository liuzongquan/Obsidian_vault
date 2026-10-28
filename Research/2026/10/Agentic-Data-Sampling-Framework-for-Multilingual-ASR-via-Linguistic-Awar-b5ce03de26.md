---
title: "Agentic Data Sampling Framework for Multilingual ASR via Linguistic-Aware Error-Driven Optimization"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36538"
tags: ["多语言ASR", "数据采样", "LLM智能体"]
---

# Agentic Data Sampling Framework for Multilingual ASR via Linguistic-Aware Error-Driven Optimization

提出语言感知的智能体数据采样框架，用LLM分析ASR错误并选择采样策略，12种Common Voice语言以更少数据优于全量训练。

[阅读原文](https://arxiv.org/abs/2610.36538)

## 内容

arXiv:2610.36538v1 Announce Type: new
Abstract: Multilingual automatic speech recognition (ASR) has achieved rapid progress with large-scale pretrained models and multilingual speech corpora. Previous studies have proved the pivotal role of data sampling in multilingual ASR performance. However, existing sampling strategies largely rely on time-consuming manual, heuristic-based designs. To address this, we propose a linguistic-aware agentic data sampling framework that introduces a data sampling LLM agent into the multilingual ASR training loop. The agent is driven by a linguistically grounded rubric that analyzes ASR errors from phonological, morphological, and syntactic perspectives, and uses the resulting feedback together with training statistics, budget constraints, and algorithm profiles to select domain-level, sample-level, and token-level sampling strategies. This design turns evaluation results into adaptive data-selection decisions rather than treating WER/CER as final endpoints only. We conduct experiments on twelve Common Voice languages using Whisper-medium as the ASR backbone. The results show that our method achieves performance better than full-data training while using less training data and lower computational resources, and substantially accelerates training convergence compared to conventional sampling strategies.
