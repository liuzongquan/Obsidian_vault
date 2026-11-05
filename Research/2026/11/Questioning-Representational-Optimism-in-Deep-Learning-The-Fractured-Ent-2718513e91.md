---
title: "Questioning Representational Optimism in Deep Learning: The Fractured Entangled Representation Hypothesis"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2505.11581"
tags: ["表征乐观主义", "断裂纠缠表征", "观点论文"]
---

# Questioning Representational Optimism in Deep Learning: The Fractured Entangled Representation Hypothesis

观点论文对比进化搜索与SGD训练网络，提出SGD模型存在断裂纠缠表征FER，可能损害泛化与持续学习。

[阅读原文](https://arxiv.org/abs/2505.11581)

## 内容

arXiv:2505.11581v2 Announce Type: replace
Abstract: Much of the excitement in modern AI is driven by the observation that scaling up existing systems leads to better performance. But does better performance necessarily imply better internal representations? While the representational optimist assumes it must, this position paper challenges that view. We compare neural networks evolved through an open-ended search process to networks trained via conventional stochastic gradient descent (SGD) on the simple task of generating a single image. This minimal setup offers a unique advantage: each hidden neuron's full functional behavior can be easily visualized as an image, thus revealing how the network's output behavior is internally constructed neuron by neuron. The result is striking: while both networks produce the same output behavior, their internal representations differ dramatically. The SGD-trained networks exhibit a form of disorganization that we term fractured entangled representation (FER). Interestingly, the evolved networks largely lack FER, even approaching a unified factored representation (UFR). In large models, FER may be degrading core model capacities like generalization, creativity, and (continual) learning. Therefore, understanding and mitigating FER could be critical to the future of representation learning.
