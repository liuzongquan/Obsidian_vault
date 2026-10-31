---
title: "ConvRoute-ViT: Convolutional Token Routing for Efficient Vision Transformers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38284"
tags: ["ConvRoute-ViT", "Token路由", "ViT加速"]
---

# ConvRoute-ViT: Convolutional Token Routing for Efficient Vision Transformers

提出卷积式token路由机制，保留关键patch并把其余压缩为摘要token，在CIFAR-100与TinyImageNet上降低计算量。

[阅读原文](https://arxiv.org/abs/2610.38284)

## 内容

arXiv:2610.38284v1 Announce Type: new
Abstract: Vision Transformers (ViTs) achieve strong image recognition performance, but their self-attention increases quadratically with the number of input tokens and makes them computationally expensive. The standard implementation of ViT models treats all patch tokens with equal importance across every layer of the model. This uniform treatment introduces redundant computation and may reduce the model's focus on the most discriminative object regions. In this paper, we propose ConvRoute-ViT, a convolutional token routing mechanism for efficient vision transformers that performs token reduction through convolutional routing. Our model preserves the most relevant patch tokens according to class-token attention at selected layers, while the remaining tokens are spatially reorganized and compressed into a compact set of convolutional summary tokens. This design reduces the sequence length without completely removing the contextual information of the less informative tokens. By applying the routing process hierarchically, the proposed framework constructs compact and discriminative representations for deeper layers. Experiments on CIFAR-100 and TinyImageNet show that ConvRoute-ViT improves computational efficiency while maintaining classification accuracy compared with the base ViT.
