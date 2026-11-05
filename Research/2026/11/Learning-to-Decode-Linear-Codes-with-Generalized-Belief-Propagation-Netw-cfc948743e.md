---
title: "Learning to Decode Linear Codes with Generalized Belief Propagation Network"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06874"
tags: ["GBPNet", "神经解码器", "置信传播"]
---

# Learning to Decode Linear Codes with Generalized Belief Propagation Network

提出GBPNet神经解码器，保留Tanner图消息传递并学习消息缩放，误码率低于BP与已有神经解码器。

[阅读原文](https://arxiv.org/abs/2611.06874)

## 内容

arXiv:2611.06874v1 Announce Type: new
Abstract: Error correcting codes are a fundamental component of communication systems, enabling reliable data transmission over noisy channels. Recently, neural decoders have demonstrated notable performance gains over classical iterative algorithms. In this paper, we propose a Generalized Belief Propagation Network (GBPNet) that preserves message-passing symmetry while enhancing the decoder's learning capability. The architecture uses cascaded variable-node updates and learned element-wise message scaling while retaining the Tanner graph structure. We also introduce two training strategies, progressive training and high-SNR training, that improve decoding accuracy. Experimental results on several linear codes show that GBPNet achieves lower bit error rates than conventional belief propagation and the evaluated state-of-the-art neural decoders.
