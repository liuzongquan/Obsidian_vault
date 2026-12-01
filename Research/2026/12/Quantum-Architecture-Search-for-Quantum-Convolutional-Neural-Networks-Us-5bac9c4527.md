---
title: "Quantum Architecture Search for Quantum Convolutional Neural Networks Using Double Deep Q-Networks and Bayesian Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39879"
tags: ["量子架构搜索", "QCNN", "贝叶斯优化"]
---

# Quantum Architecture Search for Quantum Convolutional Neural Networks Using Double Deep Q-Networks and Bayesian Optimization

用双深度Q网络与贝叶斯优化搜索QCNN双比特ansatz，24个方案中13个仅含两个CNOT门。

[阅读原文](https://arxiv.org/abs/2611.39879)

## 内容

arXiv:2611.39879v1 Announce Type: cross
Abstract: The performance of quantum convolutional neural networks (QCNNs) depends on the choice of parameterized quantum circuits used as their convolutional building blocks. In this work, we investigate quantum architecture search for designing two-qubit ansatzes in QCNNs using double deep Q-networks (DDQN) and Bayesian optimization (BO). While DDQN constructs candidate circuits sequentially using length-dependent adaptive accuracy baselines, BO explores complete gate sequences through a probabilistic surrogate model. Both approaches are evaluated on binary classification tasks derived from MNIST and Fashion-MNIST under angle and amplitude encoding. Although circuit complexity is not explicitly penalized during the search, thirteen of the twenty-four selected ansatzes contain only two CNOT gates, seven of which achieve higher classification accuracies than the universal $SU(4)$ reference ansatz. As an additional investigation, we examine cross-task transfer by reusing source-trained quantum convolutional layers with both their architectures and variational parameters frozen. These findings highlight the potential of automated architecture search for identifying task-dependent and compact quantum convolutional building blocks.
