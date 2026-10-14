---
title: "Training LLMs Beyond Next Token Prediction - Filling the Mutual Information Gap"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2511.00198"
tags: ["MaxMI", "目标token组织", "互信息"]
---

# Training LLMs Beyond Next Token Prediction - Filling the Mutual Information Gap

提出基于互信息的Max(MI(S;t))启发式选择信息丰富的目标token，在多任务上超越标准NTP。

[阅读原文](https://arxiv.org/abs/2511.00198)

## 内容

arXiv:2511.00198v2 Announce Type: replace-cross
Abstract: Autoregressive language models are usually trained with next-token prediction under a fixed left-to-right target order. This paper studies target-token organization as a training-time design choice across arithmetic reasoning, multi-label text classification, and text generation. Controlled order studies show that the default NTP order can be far from the best-performing tested organization, while fixed hand-crafted orders such as reverse order do not generalize across tasks. To address this, Max(MI(S;t)) is introduced as a deterministic mutual-information-based heuristic that prioritizes information-rich target tokens. For fixed-length outputs, it constructs task-specific prediction orders; for open-vocabulary text generation, the same principle is applied through lightweight prefix augmentation. Experiments with GPT-style models and pretrained Llama/Qwen variants show that Max(MI(S;t)) often improves over standard NTP and simple baselines such as reverse order, TF-IDF, and conditional-probability selection, without changing model architecture or autoregressive decoding.
