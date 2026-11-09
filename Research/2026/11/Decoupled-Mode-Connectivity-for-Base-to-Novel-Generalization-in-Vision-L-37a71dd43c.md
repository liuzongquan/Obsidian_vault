---
title: "Decoupled Mode Connectivity for Base-to-Novel Generalization in Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09655"
tags: ["DMC", "提示学习", "基类到新类"]
---

# Decoupled Mode Connectivity for Base-to-Novel Generalization in Vision-Language Models

提出解耦模式连接DMC，为专门化与泛化各设一条提示，在11个数据集上提升调和均值。

[阅读原文](https://arxiv.org/abs/2611.09655)

## 内容

arXiv:2611.09655v1 Announce Type: new
Abstract: Prompt learning adapts vision-language models such as CLIP by optimizing a short learnable prompt. The cross-entropy objective pulls this prompt toward
base-class specialization, whereas generalization to unseen classes benefits from staying close to CLIP's zero-shot feature space. Because both objectives
act on the same prompt, their gradients conflict at convergence, and in our experiments no single-prompt loss design clearly improves on the cosine
baseline. We propose Decoupled Mode Connectivity (DMC), which gives each objective its own prompt. Starting from a base-trained prompt, DMC trains a
specialization prompt and a generalization prompt, and merges their text features with a fixed coefficient at test time, at the inference cost of a single
prompt. A linear mode connectivity (LMC) corridor in text-feature space keeps the classification loss low for every classifier interpolated between the two
endpoints, and a Visual Anchor KL term preserves CLIP's zero-shot class-similarity distribution of each image during specialization. We further argue that
such regularizers should satisfy class-permutation invariance (CPI), and show via Fano's inequality, in an idealized model, that violating CPI
lower-bounds the drop in novel accuracy by a term proportional to the mutual information between the prompt and the base-class labels. Across 11 datasets,
DMC improves the average harmonic mean of base and novel accuracy over MergeTune for both CoOp and KgCoOp, and its interpolation curves pass beyond the
single-prompt operating point, shifting the base-novel frontier rather than trading along it. Code is available at https://github.com/IemProg/DMC.
