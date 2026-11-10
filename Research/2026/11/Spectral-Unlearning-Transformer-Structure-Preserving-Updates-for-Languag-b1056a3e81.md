---
title: "Spectral Unlearning: Transformer Structure-Preserving Updates for Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11902"
tags: ["机器遗忘", "谱更新", "矩阵优化"]
---

# Spectral Unlearning: Transformer Structure-Preserving Updates for Language Models

论文提出谱遗忘框架，把标准遗忘目标与矩阵结构优化结合，在记忆、隐私与效用的调和均值上稳定优于多种基线。

[阅读原文](https://arxiv.org/abs/2611.11902)

## 内容

arXiv:2611.11902v1 Announce Type: cross
Abstract: Machine unlearning in large language models (LLMs) aims to remove specific learned knowledge, capabilities, or behaviors while preserving model utility. Existing methods have mostly focused on the design of unlearning objectives, while largely overlooking the intrinsic matrix structure of transformer weights. In particular, standard optimizers operate on independent scalar coordinates, thereby ignoring this matrix structure. We propose spectral unlearning, an update framework that combines standard unlearning objectives with matrix-structured optimization. We show that the spectral update corresponds to the steepest-descent direction for transformers composed of linear layers with normalized inputs and outputs. Our approach is applied on top of existing unlearning methods and evaluated across complementary axes of memorization, privacy, and utility, summarized via their harmonic mean. Spectral unlearning consistently outperforms a broad range of baselines and closes most of the gap to a retain-trained reference. Code is available at https://github.com/unlearn-ml/spectral-unlearning/.
