---
title: "Meta-Learning Preferences for Multilingual LLM Alignment"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.13315"
tags: ["元学习", "多语言对齐", "DPO"]
---

# Meta-Learning Preferences for Multilingual LLM Alignment

提出用于多语言RLHF与DPO的元学习框架，学习可迁移初始化，仅100条目标语言偏好样本即获最高33.4%胜率提升。

[阅读原文](https://arxiv.org/abs/2607.13315)

## 内容

arXiv:2607.13315v3 Announce Type: replace
Abstract: Unequal availability of human preference data across languages poses a significant challenge for aligning large language models in multilingual settings. To address the lack of sufficient data in low-resource language alignment, we propose a meta-learning framework for Reinforcement Learning from Human Feedback and Direct Preference Optimization. By leveraging preference data from other languages, our framework learns a transferable initialization that enables effective adaptation to a target language with minimal data. We provide theoretical guarantees for both the meta-reward modeling and meta-policy optimization settings, and empirically demonstrate the effectiveness of our approach on multilingual benchmarks. In an extremely low-resource setting with only 100 target-language preference samples, our approach achieves up to $33.4\%$ win-rate improvements over baseline methods, and consistently outperforms baselines across multiple target languages and model scales. Our approaches retain these advantages across different combinations of meta-training languages and varying linguistic distances from the target languages.
