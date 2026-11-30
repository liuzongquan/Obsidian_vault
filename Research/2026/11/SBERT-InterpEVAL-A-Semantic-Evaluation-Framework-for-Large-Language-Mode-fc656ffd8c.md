---
title: "SBERT-InterpEVAL: A Semantic Evaluation Framework for Large Language Models in Fine-Grained Mental Health Topic Classification"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36170"
tags: ["心理健康分类", "语义评估", "模型适配"]
---

# SBERT-InterpEVAL: A Semantic Evaluation Framework for Large Language Models in Fine-Grained Mental Health Topic Classification

提出SBERT-InterpEVAL语义评估框架，公平比较掩码与因果模型的心理健康主题分类。

[阅读原文](https://arxiv.org/abs/2611.36170)

## 内容

arXiv:2611.36170v1 Announce Type: cross
Abstract: It is estimated that 46% of EU citizens experienced psychosocial issues in 2023, highlighting the need for scalable tools to support mental healthcare. Natural language processing can assist clinicians by automatically analyzing users' written expressions, enabling diagnosis and longitudinal monitoring. While prior research has focused on fine-tuning language models to identify specific mental health conditions (e.g., anxiety or depression), it remains unclear whether domain-adapted models generalize to fine-grained classification of diverse mental health topics, including conditions, causes, and symptoms, compared with their general-domain counterparts. This challenge is compounded by the scarcity of richly annotated datasets and the lack of fair evaluation methodologies across different language model architectures. To address these gaps, we evaluate two conversational datasets comprising more than 28 mental health topics and introduce a semantic evaluation framework that enables equitable zero-shot comparison between masked (RoBERTa) and causal (Llama-2) language models by projecting model outputs and topic labels into a shared embedding space. We further compare general-purpose and mental-health-adapted variants using both zero-shot prompting and embedding-based classification. Our results reveal that open-domain models can unexpectedly outperform domain-adapted models under zero-shot evaluation, whereas this advantage diminishes or reverses when using embedding extraction. Additionally, causal language models generally outperform masked language models in topic recognition, albeit at greater computational cost. These findings demonstrate that conclusions about domain adaptation depend strongly on the evaluation strategy and highlight the importance of employing complementary evaluation methods when assessing language models for fine-grained mental health topic classification.
