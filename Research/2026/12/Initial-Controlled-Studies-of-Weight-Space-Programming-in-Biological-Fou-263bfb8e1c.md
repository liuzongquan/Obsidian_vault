---
title: "Initial Controlled Studies of Weight Space Programming in Biological Foundation Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02470"
tags: ["权重空间编程", "GPT-6 Astra", "生物基础模型"]
---

# Initial Controlled Studies of Weight Space Programming in Biological Foundation Models

GPT-6 Astra以权重编辑提升C2S模型未见细胞类型召回，但不及简单标记基因列表基线。

[阅读原文](https://arxiv.org/abs/2612.02470)

## 内容

arXiv:2612.02470v1 Announce Type: cross
Abstract: Weight-space programming asks a large language model (LLM) to change a network by writing its weights, with no gradients or training. Unlike traditional weight updates through optimizers and stochastic gradient descent, weight-space programming provides the potential to make directed edits to neural network weights that achieve targeted objectives such as improved performance or steerable generation. Biological domains such as transcriptomics are prime examples of where controllable generation can benefit model behavior and performance, controlling class predictions or improving performance by editing weight dependence on certain inputs. In this work, we conduct an initial study of the ability of the LLM GPT-6 Astra to perform weight-space edits on transcriptomic foundation models, specifically Cell2Sentence (C2S). Natural killer (NK), B and dendritic cells were held out of the fine-tuning of a small 14M C2S model, whose base model had seen their expression but never their names, and in this model GPT-6 Astra was able to change 256 to 768 weights, which raised recall on those unseen labels from 0 before the edit to a median over 3 sessions of 0.787 for NK cells (range 0.043 to 0.931), 0.336 for B cells (0.076 to 0.393) and 0.495 for dendritic cells (0.248 to 0.581). A marker gene list written by the same LLM, with no model at all, recovers more of these cells than the edits do: set to give the label to as many other cells as each edit did, its median recall is 0.967 for NK, 0.927 for B and 0.866 for dendritic. These results represent an initial demonstration of zero-shot behavior induced in biological foundation models through weight-space editing, and raise an interesting direction of language-guided weight-space editing for targeted behaviors, while showing that in these tests the edits did not exceed a simple marker-list baseline.
