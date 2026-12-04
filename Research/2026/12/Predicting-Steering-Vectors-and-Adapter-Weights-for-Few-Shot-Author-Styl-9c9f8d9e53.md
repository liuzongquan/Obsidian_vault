---
title: "Predicting Steering Vectors and Adapter Weights for Few-Shot Author-Style Transfer"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.03163"
tags: ["作者风格迁移", "引导向量", "LoRA超网络"]
---

# Predicting Steering Vectors and Adapter Weights for Few-Shot Author-Style Transfer

对比三种少样本作者风格迁移方法，超网络预测LoRA在风格模仿与输出质量间折中最佳。

[阅读原文](https://arxiv.org/abs/2610.03163)

## 内容

arXiv:2610.03163v2 Announce Type: replace-cross
Abstract: Adapting large language models to an individual author's style from a few examples is challenging, and scientific writing sharpens the difficulty: formal conventions leave little surface variation, and authors write about their own topics, so extracted ``style'' easily entangles with content. We study style-conditioned abstract generation from a few example abstracts per author and propose three methods: (1) contrastive activation steering, (2) a network that predicts steering vectors, and (3) a hypernetwork that predicts LoRA adapters. We find a consistent trade-off between style imitation and output quality: fine-tuning buys most of the available style signal but forfeits fluency, while the hypernetwork achieves the best trade-off on both seen and unseen authors. Our steering operates at author level, contrasting an author's abstracts against style-neutral generations for the same content. This holds topic fixed, removes the need for a predefined style inventory, and outperforms inventory-based steering. Moreover, our analyses demonstrate that manually extracted and predicted steering vectors are near-orthogonal yet score comparably, indicating that style conditioning here can admit at least two unrelated directions rather than requiring one particular axis.
