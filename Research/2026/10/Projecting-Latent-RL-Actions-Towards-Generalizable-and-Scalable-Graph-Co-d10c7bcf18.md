---
title: "Projecting Latent RL Actions: Towards Generalizable and Scalable Graph Combinatorial Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.19721"
tags: ["图组合优化", "潜动作", "强化学习"]
---

# Projecting Latent RL Actions: Towards Generalizable and Scalable Graph Combinatorial Optimization

基于Wolpertinger框架提出潜空间投影智能体做图组合优化，单次前向预测潜动作后解码，推理快6.41倍、泛化提升最多75%。

[阅读原文](https://arxiv.org/abs/2605.19721)

## 内容

arXiv:2605.19721v2 Announce Type: replace
Abstract: Graph combinatorial optimization (GCO) has attracted growing interest, as many NP-hard problems naturally admit graph formulations, yet their combinatorial explosion renders exact methods computationally intractable. Recent advances in Reinforcement Learning (RL) combined with Graph Neural Networks (GNNs) have significantly improved learning-based GCO solvers. However, existing approaches face limitations in both generalization across diverse graph instances and computational scalability as action spaces grow. To address both challenges, we introduce \textit{projection agents}, a GCO methodology built on the Wolpertinger framework and adapted to a shared GNN-based latent space for observations and actions. These agents are trained to solve GCO problems by predicting a desired latent action in a single forward pass, which is subsequently decoded into a valid discrete action in the graph using the latent space. Across diverse benchmarks, our approach achieves up to 6.41$\times$ faster inference and up to 75\% better generalization than existing solutions using a simple nearest-neighbor decoding, while opening the door to strong RL performance in super-linear decision spaces with multiple interdependent variables. Finally, we release \texttt{LaGCO-RL}, a Python library that automates latent action-space construction and supports existing RL-GCO solutions, promoting reproducibility and adaptation to new GCO benchmarks.
