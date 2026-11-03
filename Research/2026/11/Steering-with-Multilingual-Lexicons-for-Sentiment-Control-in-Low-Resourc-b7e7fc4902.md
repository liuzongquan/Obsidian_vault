---
title: "Steering with Multilingual Lexicons for Sentiment Control in Low-Resource Languages"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03317"
tags: ["激活引导", "多语词典", "低资源语言"]
---

# Steering with Multilingual Lexicons for Sentiment Control in Low-Resource Languages

用多语言情感词典替代句子级对比数据构建引导向量，缓解低资源语言的表示崩塌。

[阅读原文](https://arxiv.org/abs/2611.03317)

## 内容

arXiv:2611.03317v1 Announce Type: new
Abstract: Activation steering offers a lightweight mechanism for controlling model behavior, but existing methods depend on sentence-level contrastive data that is unavailable for most of the world's languages. We show that multilingual sentiment lexicons are a viable substitute across three model families: aggregated multilingual lexicons outperform English-derived steering vectors for mid- and low-resource languages, while monolingual lexicons remain stronger for languages a model has specialized in during pre-training. The steering efficacy is mechanistically dictated by both representational density and pre-training priors. Large-magnitude English vectors overwhelm the compact representations of low-resource languages, causing "linguistic collapse." This fragility is mitigated by the norm-dampening of multilingual aggregation. Architectural biases, including bilingual specialization penalty and latent numerical rigidity, also heavily constrain cross-lingual steering responsiveness. Ultimately, our work establishes lexicons as a practical steering signal and offers a comprehensive mechanistic account of cross-lingual steering dynamics.
