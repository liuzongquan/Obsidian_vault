---
title: "PrefReward: Learning User Preference Matrix for Personalized Text Generation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.21067"
tags: ["PrefReward", "个性化生成", "偏好矩阵"]
---

# PrefReward: Learning User Preference Matrix for Personalized Text Generation

提出PrefReward，显式提取用户偏好矩阵并以KL奖励指导解码，LongLaMP上优于检索基线。

[阅读原文](https://arxiv.org/abs/2607.21067)

## 内容

arXiv:2607.21067v2 Announce Type: replace
Abstract: Large Language Models (LLMs) have demonstrated remarkable ability in generating personalized content by leveraging user histories and contextual cues. However, most existing personalization approaches rely on implicit representations within model parameters, making it difficult to interpret user-specific preferences or effectively handle long-context dependencies. To address these challenges, we propose PrefReward, a novel preference-aware generative framework that explicitly models user styles through a structured preference matrix and integrates it into the decoding process as a reward signal. PrefReward consists of two stages: (1) extracting a user-specific preference matrix that summarizes individual stylistic tendencies, and (2) using the matrix to guide generation via a KL-divergence-based reward function. Experiments on the LongLaMP dataset show that PrefReward outperforms retrieval-based baselines and context steering method in both generation quality and personalization interpretability.
