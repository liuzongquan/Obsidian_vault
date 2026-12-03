---
title: "A Hybrid of Generative and Discriminative Models Based on the Gaussian-coupled Softmax Layer"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2305.05912"
tags: ["高斯耦合Softmax", "生成判别混合", "半监督学习"]
---

# A Hybrid of Generative and Discriminative Models Based on the Gaussian-coupled Softmax Layer

提出高斯耦合softmax层，使单一神经网络同时估计类后验与输入数据分布，应用于半监督学习与置信度校准。

[阅读原文](https://arxiv.org/abs/2305.05912)

## 内容

arXiv:2305.05912v2 Announce Type: replace-cross
Abstract: Generative models offer advantageous characteristics for classification tasks, such as the availability of unsupervised data and calibrated confidence. In contrast, discriminative models have advantages in terms of their potential to outperform their generative counterparts and the simplicity of their model structures and learning algorithms. In this paper, we propose a method to train a hybrid of discriminative and generative models in a single neural network (NN), which exhibits the characteristics of both models. The key idea is the Gaussian-coupled softmax layer, which is a fully connected layer with a softmax activation function coupled with Gaussian distributions. This layer can be embedded into an NN-based classifier and allows the classifier to estimate both the class posterior distribution and the input data distribution. We demonstrate that the proposed hybrid model can be applied to semi-supervised learning and confidence calibration. The code is available at https://github.com/HideakiHayashi/gc-softmax
