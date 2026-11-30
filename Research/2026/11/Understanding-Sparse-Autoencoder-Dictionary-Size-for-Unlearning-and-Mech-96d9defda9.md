---
title: "Understanding Sparse Autoencoder Dictionary Size for Unlearning and Mechanistic Interpretability in LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35253"
tags: ["稀疏自编码器", "机器遗忘", "可解释性"]
---

# Understanding Sparse Autoencoder Dictionary Size for Unlearning and Mechanistic Interpretability in LLMs

研究SAE字典大小与层位置对遗忘和可解释性影响，大字典仅在大模型提升选择性。

[阅读原文](https://arxiv.org/abs/2611.35253)

## 内容

arXiv:2611.35253v1 Announce Type: cross
Abstract: Machine unlearning aims to remove targeted knowledge from language models while preserving retained capabilities. This paper studies how sparse autoencoder (SAE) design choices of dictionary size and layer placement affect SAE-guided unlearning and mechanistic interpretability. With task of ficticious unlearning for LLMs (TOFU) as our benchmark, we train SAEs across layers and dictionary sizes from 4K to 64K for GPT-2 Small, Medium, Large, and Llama 3.2 1B, then suppress features most specific to forget examples during inference. Results show that dictionary size has a scale-dependent effect: larger dictionaries substantially improve forget-retain selectivity in larger models, but provide little or no benefit for smaller models. This pattern aligns with interpretability measurements, where larger dictionaries reduce feature overlap in large models. Layer choice also affects unlearning, but no consistent cross-model pattern arises.
