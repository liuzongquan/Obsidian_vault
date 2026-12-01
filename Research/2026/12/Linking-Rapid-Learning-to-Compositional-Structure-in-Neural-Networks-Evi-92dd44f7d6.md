---
title: "Linking Rapid Learning to Compositional Structure in Neural Networks: Evidence from Additive Analogies in Meta-Learned Parameter Spaces"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.17314"
tags: ["元学习", "加性类比", "参数空间"]
---

# Linking Rapid Learning to Compositional Structure in Neural Networks: Evidence from Additive Analogies in Meta-Learned Parameter Spaces

在元学习网络中寻找函数表示的加性类比，重组参数向量即可实现目标函数，且比预训练网络更稳健。

[阅读原文](https://arxiv.org/abs/2611.17314)

## 内容

arXiv:2611.17314v2 Announce Type: replace-cross
Abstract: Humans can learn rapidly from limited experience, while neural networks typically require extensive training. In this work, we investigate what properties of a neural network can enable it to learn rapidly. We study neural networks that have been optimized via meta-learning, a technique that exposes a network to many related functions to facilitate its subsequent learning of similar functions. Prior work has shown that meta-learned networks can learn new functions rapidly, but how they do so remains unclear. To investigate their internal structure, we take inspiration from classic work demonstrating additive relationships among the learned vectors that neural networks use to represent words (e.g., "king" minus "man" plus "woman" approximates "queen"). Analogously, we look for additive relationships among a meta-learned network's "representations" of different functions; when such a network rapidly learns to implement a specific function, its adapted parameter values can be concatenated into a single vector that we treat as representing that function. We find that these vectors can be added and subtracted according to symbolic relationships among the functions they represent, yielding new parameter vectors that represent the functions predicted by the corresponding symbolic manipulations; that is, the recombined vectors specify networks that implement the intended functions without directly learning them. These additive analogies emerge across neural architectures and function domains and are substantially more robust for meta-learned networks than for randomly initialized or pre-trained networks. Our results suggest that meta-learning can tune a network's starting point to organize subsequent learning along systematic, functionally meaningful trajectories through the space of possible parameter vectors, providing a geometric basis for realizing inductive biases in neural networks.
