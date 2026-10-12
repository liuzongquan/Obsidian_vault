---
title: "Language Models Have Interpretable Narrative Mechanisms"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12989"
tags: ["叙事机制", "可解释性", "注意力头"]
---

# Language Models Have Interpretable Narrative Mechanisms

在GPT-2、Gemma-2和Llama-3.1中发现与叙事性相关的注意力头、MLP神经元和SAE特征，消融实验提供因果证据。

[阅读原文](https://arxiv.org/abs/2610.12989)

## 内容

arXiv:2610.12989v1 Announce Type: new
Abstract: We investigate whether language models contain internal components that contribute to representing narrativity, the degree to which a text exhibits narrative properties. Across GPT-2-Small, Gemma-2-2B, and Llama-3.1-8B, we identify attention heads, MLP neurons, and sparse autoencoder features whose activations correlate with narrativity. Ablating selected neuron and feature sets increases next-token prediction loss more for high-narrativity than for low-narrativity texts, and reduces the narrativity of open-ended generations. On downstream benchmarks, the largest effects occur in story completion and narrative question answering, although they vary across models and languages; results on confabulation and hallucination benchmarks are mixed. These findings provide causal evidence that selected sets of narrative-associated components contribute to model behaviour, while their internal organisation, relation to narrative theory, and broader functions remain open questions.
