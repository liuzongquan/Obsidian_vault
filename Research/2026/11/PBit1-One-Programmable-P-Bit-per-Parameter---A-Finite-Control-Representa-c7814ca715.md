---
title: "PBit1: One Programmable P-Bit per Parameter - A Finite-Control Representation of Pretrained Networks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19588"
tags: ["PBit1", "权重表示", "GPT-2"]
---

# PBit1: One Programmable P-Bit per Parameter - A Finite-Control Representation of Pretrained Networks

提出PBit1，为每个参数分配一个可编程p-bit，GPT-2困惑度仅升0.66%，DistilBERT准确率基本不变。

[阅读原文](https://arxiv.org/abs/2611.19588)

## 内容

arXiv:2611.19588v1 Announce Type: cross
Abstract: We introduce PBit1, a finite-control representation of pretrained neural networks that assigns one programmable p-bit to each learned parameter. A 12-bit command sets its probability, a shared affine range maps that probability to the weight domain, and temporal observations reconstruct the weight for inference. Operator-aware range grouping and sensitivity-based sampling allocation adapt the representation to the network. Across five independent weight draws at 32,768 observations per scalar, selected configurations preserve task quality in GPT-2, DistilBERT, and LFM3-1.7B with every learned scalar converted and no fine-tuning. GPT-2 and LFM3 perplexity increase by approximately 0.66% and 0.26%, respectively, while DistilBERT accuracy changes from 87.51% to 87.49%. A sensitivity-based policy reduces GPT-2 reconstruction observations by 41.7% while retaining the quality criterion. Complete-model evaluations reuse reconstructed weights in BF16 inference, and THRML operator experiments examine native sampling and spatial-temporal tradeoffs. Together, these results establish PBit1 as a concrete construction for studying finite-control weight representation and temporal reconstruction in pretrained networks.
