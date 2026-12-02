---
title: "Natural Language Dictionaries: Learning Interpretable Decompositions of LLM Behavior"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00242"
tags: ["自然语言字典", "可解释分解", "行为引导"]
---

# Natural Language Dictionaries: Learning Interpretable Decompositions of LLM Behavior

提出自然语言字典NLD，用可训练软提示学习行为描述并找到对应激活方向，在社交谄媚、欺骗与情绪上比PCA和SAE更贴合方向。

[阅读原文](https://arxiv.org/abs/2612.00242)

## 内容

arXiv:2612.00242v1 Announce Type: new
Abstract: Large language model (LLM) research often treats broad behaviors such as sycophancy as a single unit. Yet responses that share a broad behavior can reflect separate underlying behaviors. One sycophantic response may agree with the user, while another praises them. These are more than differences in wording, since the model itself represents these behaviors separately. But splitting a broad behavior by hand may miss this internal structure, and methods such as PCA and sparse autoencoders (SAEs) produce descriptions that often sound plausible but fail to track their directions. We propose Natural Language Dictionaries (NLD), which learns a small set of natural-language descriptions directly from examples of the behavior. Each description starts as a trainable soft prompt that the model uses to rate how strongly a response expresses it. NLD trains these prompts so that their ratings together explain how responses with the behavior differ from one another, and then finds directions in the model's activations that track and steer each one. Across social sycophancy, deception, and emotion, NLD's descriptions consistently match their directions more closely than those of PCA and SAEs. NLD dictionaries are also more selective, as steering along one entry changes its own behavior more than the others. Finally, both NLD's descriptions and its directions detect the behavior in new datasets, matching or exceeding PCA, SAEs, and expert taxonomies.
