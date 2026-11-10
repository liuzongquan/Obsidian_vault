---
title: "Is Persona Generalization Predictable?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12864"
tags: ["人格泛化", "on-the-line", "微调"]
---

# Is Persona Generalization Predictable?

论文发现人格泛化在不同超参下呈近似probit线性关系且跨模型家族共享，仅微调后层可保持域内学习同时降低域外错位。

[阅读原文](https://arxiv.org/abs/2611.12864)

## 内容

arXiv:2611.12864v1 Announce Type: new
Abstract: Persona generalization occurs when fine-tuning a language model in one domain induces behavioral changes in others -- for example, the broadly unsafe behavior observed in emergent misalignment. We discover a surprising "on-the-line" phenomenon in persona generalization: in-domain and out-of-domain persona rates across various fine-tuning hyperparameters follow an approximately probit-linear relationship, and the specific probit-linear relationship is surprisingly shared even across model families and model sizes, including Qwen and Llama. Training choices that leave the set of trainable parameters unchanged, such as learning rate, weight decay, and training duration, largely move models along the same line, reducing transfer mainly by weakening in-domain learning. Changing which layers are fine-tuned, however, can change the slope. For unsafe behavior, fine-tuning only later layers yields shallower slopes, retaining strong in-domain learning while reducing out-of-domain misalignment. This "on-the-line" phenomenon unifies unexpected, isolated observations of persona generalization within a quantitative framework for predicting and controlling behavioral transfer.
