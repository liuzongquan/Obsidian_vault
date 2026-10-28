---
title: "Same Verdict, Different Readers: Personalizing Fact-Checking Explanations from Relative Preferences"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37380"
tags: ["事实核查", "个性化解释", "偏好学习"]
---

# Same Verdict, Different Readers: Personalizing Fact-Checking Explanations from Relative Preferences

提出PERPL通过模拟读者相对偏好学习个性化事实核查解释改写，偏好对齐优于更大通用模型且保持事实忠实。

[阅读原文](https://arxiv.org/abs/2610.37380)

## 内容

arXiv:2610.37380v1 Announce Type: new
Abstract: Fact-checking explanations help Web users understand why a claim receives its verdict, yet the same explanation may not satisfy readers with different backgrounds and preferences. We formulate Faithful Personalized Fact-Checking Explanation Rewriting, which adapts an existing explanation to individual readers while preserving factual fidelity. Rather than relying on reader-written reference explanations, we learn personalized rewriting from the relative preferences of LLM-simulated readers. However, this presents two challenges: distinguishing persona-specific preferences from general explanation quality and learning beyond a limited set of predefined explanation styles. To address these challenges, we propose Personalized Explanation Rewriting via Preference Learning (PERPL), a framework consisting of two components. Simulated Preference Construction derives persona-specific supervision from simulated reader preferences through cross-persona reciprocal pairing. Progressive Preference Learning first trains a lightweight rewriter on the constructed supervision and then refines it through exploration-guided preference optimization, enabling it to discover preferred explanations beyond the predefined styles. Extensive experiments demonstrate that PERPL outperforms much larger general-purpose LLMs in personalized preference alignment while maintaining high factual fidelity.
