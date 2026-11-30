---
title: "Who Drives the Probability Game of VLMs? A Temporal Causal Drive Evaluation Framework"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.02000"
tags: ["VLM评测", "因果驱动", "视频问答"]
---

# Who Drives the Probability Game of VLMs? A Temporal Causal Drive Evaluation Framework

提出时序因果驱动评测框架，用干预与后门调整量化视觉、问题与已生成前缀对答案的贡献。

[阅读原文](https://arxiv.org/abs/2609.02000)

## 内容

arXiv:2609.02000v2 Announce Type: replace
Abstract: Evaluating vision-language models (VLMs) requires knowing both whether an answer is correct and what information supports it. Current answer-level scores offer only limited insight into the respective contributions of visual inputs, questions, and generated prefixes, or how these contributions evolve during generation. Conventional evaluation scores can therefore hide differences in source support, making it harder to assess visual, prompt or prefix understanding and diagnose generation errors. To address this gap, we propose a temporal causal drive evaluation framework. We use a structural causal model to describe dependencies among information sources. Within this model, we apply interventions and backdoor adjustment to derive three metrics: Prefix Causal Drive (PCD), Visual Causal Drive (VCD), and Question Causal Drive (QCD). These metrics use token-level output probabilities under different source conditions, without requiring access to attention weights or hidden states. Experiments show that our metrics respond to controlled changes in questions and visual evidence, revealing differences in source support beyond answer-matching scores. Cross-model comparisons and trajectory analyses show their value for understanding how models generate answers.
