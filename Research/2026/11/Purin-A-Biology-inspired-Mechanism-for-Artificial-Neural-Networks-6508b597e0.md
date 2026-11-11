---
title: "Purin: A Biology-inspired Mechanism for Artificial Neural Networks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.31235"
tags: ["Purin", "突触效能", "CNN"]
---

# Purin: A Biology-inspired Mechanism for Artificial Neural Networks

提出生物启发Purin机制，向CNN引入突触效能调制，在AlexNet、VGG11和GoogLeNet上提升准确率。

[阅读原文](https://arxiv.org/abs/2609.31235)

## 内容

arXiv:2609.31235v2 Announce Type: replace
Abstract: Artificial neural networks (ANNs) usually represent neural transmission with fixed trainable weights during a training batch, which omits short-term changes in synaptic efficacy. In addition, the discrete time-step simulation requires additional temporal processing that many conventional ANN architectures do not use. To overcome these challenges, we propose Purin, a biology-inspired and ANN-compatible mechanism, that introduces synaptic efficacy modulation into conventional convolutional neural networks. Purin uses a time-interval-based abstraction for neural activities, which allows Purin to introduce short- and long-term synaptic efficacy changes without using discrete time-steps. Purin introduces a bounded factor to represent temporary synaptic efficacy changes, together with two weight matrices that represent input-side and output-side efficacy. The weight matrices are updated by backpropagation and interpreted as the long-term synaptic efficacy changes. Experimental results show that after removing the confounding factors in the AlexNet, VGG11, and GoogLeNet architectures, Purin improves the classification accuracies in all three models across the evaluated datasets.
