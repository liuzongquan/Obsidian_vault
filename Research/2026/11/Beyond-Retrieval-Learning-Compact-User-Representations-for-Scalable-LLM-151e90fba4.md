---
title: "Beyond Retrieval: Learning Compact User Representations for Scalable LLM Personalization"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.04547"
tags: ["TAP-PER", "用户表示", "个性化"]
---

# Beyond Retrieval: Learning Compact User Representations for Scalable LLM Personalization

提出TAP-PER用轻量用户状态前缀嵌入实现LLM个性化，六个LaMP任务优于基线且每用户参数少130倍。

[阅读原文](https://arxiv.org/abs/2606.04547)

## 内容

arXiv:2606.04547v4 Announce Type: replace-cross
Abstract: Personalizing large language models requires adapting model behavior to individual users while preserving robustness and deployment-scale efficiency. Existing approaches typically personalize LLMs either at the input level, by retrieving user histories or constructing profile prompts, or at the parameter level, by maintaining user-specific parameter-efficient modules. The former makes personalization sensitive to retrieval quality and prompt design, whereas the latter incurs storage and maintenance costs that grow with the user population. To address these limitations, we propose TAP-PER (Temporal Attentive Prefix for PERsonalization), a prefix-based framework that encodes user preferences as learnable representations, avoiding the serialization of user histories into prompts and replacing heavy per-user adapters with lightweight user-state prefix embeddings. Inspired by personalized recommendation systems, TAP-PER decomposes user modeling into user-state and query-conditioned components, and incorporates temporal signals to capture the evolving nature of user interests. Experiments on six LaMP tasks show that TAP-PER consistently outperforms prompt-based and model-based baselines across classification, rating, and generation settings. Moreover, TAP-PER uses 130x fewer per-user parameters than OPPU and roughly half the total parameter footprint of PER-PCS at the 1,000-user scale, demonstrating scalable personalization without prompt-serialized histories or heavy per-user adapters.
