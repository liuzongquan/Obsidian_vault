---
title: "Revisiting Self-Attention via Tailored Late-Interaction for Basket Completion: Modeling Product Complementarity and Purchase Intent in Retail"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01323"
tags: ["购物篮补全", "自注意力", "零售推荐"]
---

# Revisiting Self-Attention via Tailored Late-Interaction for Basket Completion: Modeling Product Complementarity and Purchase Intent in Retail

提出结合自注意力与晚交互损失的购物篮补全架构，显式解耦购买意图，在公开基准和零售数据上取得最优预测。

[阅读原文](https://arxiv.org/abs/2612.01323)

## 内容

arXiv:2612.01323v1 Announce Type: new
Abstract: In large-scale retail environments involving thousands of products, understanding how products are purchased, in particular if and how they interact together -- through complementarity or substitution -- is critical for assortment optimization, promotion planning, and store layout design. While online and offline transaction logs contain rich implicit signals of consumer behavior, effectively modeling an unordered basket of products remains a challenge due to nested purchase intents and high-dimensional product spaces. In this paper, we propose a novel architecture for basket completion that combines self-attention with a custom loss inspired by late-interaction. Our approach explicitly disentangles distinct purchase intents within a single basket, and does not impose an artificial sequence order. We introduce a tailored architecture, training scheme, and scoring function designed specifically for the set-based structure of transaction data, yielding a model that is both computationally efficient and highly interpretable. Extensive evaluations demonstrate that our method achieves state-of-the-art predictive performance on the basket completion task across multiple public benchmarks and a large-scale proprietary retail dataset from Fortenova Group, one of the leading retail company in Southeast Europe. Furthermore, we provide detailed architectural ablations and show how our learned representations can be interpreted to extract meaningful product clusters, popularity dynamics, and cross-product interactions.
