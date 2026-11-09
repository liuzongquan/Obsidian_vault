---
title: "Outgrowing the Curse of Multilinguality: Scaling Strategies for Efficient Language Adaptation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.10772"
tags: ["多语言诅咒", "模型扩容", "继续预训练"]
---

# Outgrowing the Curse of Multilinguality: Scaling Strategies for Efficient Language Adaptation

通过等算力消融发现扩容可缓解容量约束，高资源语言直接目标语扩容更省算力。

[阅读原文](https://arxiv.org/abs/2512.10772)

## 内容

arXiv:2512.10772v2 Announce Type: replace-cross
Abstract: Training high-performing language models which include medium- and lower-resource languages remains a challenge. Massively multilingual models still underperform language-specific adaptations, especially at smaller scales, due to the curse of multilinguality. In this work, we investigate scaling as an efficient strategy for adapting pretrained models to new target languages. Through comprehensive ablations matched for data and training FLOPs, we test whether upscaling from English base models enables more effective and resource-efficient adaptation than standard continued pretraining. We find that upscaling is an efficient strategy for improving target-language performance by relieving capacity constraints, especially for higher-resourced languages. An initial upscaling step in English is beneficial for low-resource languages. However, in higher-resource scenarios it is more compute-efficient to directly scale up on the target language, albeit slightly compromising data efficiency for most languages. For multilingual continued pre-training, we identify directly scaling up using the target data as the optimal setup for both data efficiency and reduced English forgetting.
