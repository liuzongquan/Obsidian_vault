---
title: "Two-Axis Event Dataset Distillation with Maturity-Decoupled Supervision"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35662"
tags: ["MaDeS", "事件数据集蒸馏", "事件相机"]
---

# Two-Axis Event Dataset Distillation with Maturity-Decoupled Supervision

提出MaDeS事件数据集蒸馏框架，从样本数与事件数两轴压缩事件流数据。

[阅读原文](https://arxiv.org/abs/2611.35662)

## 内容

arXiv:2611.35662v1 Announce Type: cross
Abstract: Event cameras record asynchronous brightness changes as streams of events, enabling efficient visual recognition at high temporal resolution. However, event streams often contain large numbers of redundant events, increasing unnecessary storage and computational costs. Dataset distillation (DD) addresses this redundancy by synthesizing a compact dataset that retains the downstream utility of the original dataset. DD has been widely studied on image, text, and point cloud datasets, but relatively little work has explored event datasets. In this paper, we propose MaDeS, an event DD framework that distills raw event data by reducing both the number of samples per class and the number of events per sample. MaDeS decouples model maturity across two objectives. It uses randomly initialized encoders to match the feature distributions of real and synthetic events, and classifiers at different levels of maturity to strengthen class discrimination in the distilled samples. These complementary signals help retain training utility under aggressive compression along both axes. Extensive experiments on various datasets and distillation budgets demonstrate that MaDeS generally outperforms representative selection and distillation baselines and that the distilled data transfer well to unseen architectures.
