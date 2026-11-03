---
title: "Latent Debate: A Surrogate Framework for Interpreting LLM Thinking towards Binary Decisions"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.01909"
tags: ["Latent Debate", "幻觉检测", "可解释性"]
---

# Latent Debate: A Surrogate Framework for Interpreting LLM Thinking towards Binary Decisions

提出潜辩论代理框架解释LLM二分类思考过程，中层分歧高与幻觉风险相关。

[阅读原文](https://arxiv.org/abs/2512.01909)

## 内容

arXiv:2512.01909v3 Announce Type: replace
Abstract: Understanding the internal `thinking' process of Large Language Models (LLMs) and %how this relates their connections to hallucinations remains a key challenge. To this end, we introduce \emph{latent debate}, a structured surrogate framework for interpreting model outputs on True/False prediction tasks through the lens of internal latent arguments and interactions amongst them. Unlike human debates, latent debate captures the hidden supporting and attacking signals that arise within a model during a single inference. We first present a model- and task-agnostic conceptual framework, and then instantiate it symbolically to approximate the thinking process of LLMs towards binary decisions. Empirical studies demonstrate that our latent debate is a faithful structured surrogate model that has highly consistent predictions with the original LLM, while providing a form of interpretability. We also demonstrate that our latent debate provides a strong baseline for hallucination detection. Specifically, we identify strong correlations between debate patterns and hallucinations, such as a high degree of disagreement in the middle layers of the latent debate surrogate is linked to a higher risk of hallucinations. Our findings suggest that latent debate provides a new framework for understanding the internal processes of LLMs.
