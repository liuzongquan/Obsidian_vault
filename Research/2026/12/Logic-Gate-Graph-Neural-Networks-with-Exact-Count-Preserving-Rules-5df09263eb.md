---
title: "Logic Gate Graph Neural Networks with Exact Count-Preserving Rules"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02147"
tags: ["LGGNN", "逻辑门GNN", "可解释性"]
---

# Logic Gate Graph Neural Networks with Exact Count-Preserving Rules

提出训练与推理均使用离散逻辑门的LGGNN，可翻译为精确电路规则，七个数据集平均准确率87.16%。

[阅读原文](https://arxiv.org/abs/2612.02147)

## 内容

arXiv:2612.02147v1 Announce Type: cross
Abstract: Many Graph Neural Network (GNN) explainers select influential subgraphs for local predictions, but do not show which patterns the GNN uses across a class. Logic-based explanations address this with logical rules over combinations of subgraph patterns (motifs). However, these rules act as surrogates to the trained GNN and can disagree with the model. Self-explainable logic GNNs, such as LogiX-GIN, train continuous units and binarize them afterward, so their rules likewise describe a network that can predict differently from the trained continuous network. We propose a Logic Gate Graph Neural Network (LGGNN) that uses discrete logic gates during training and inference. The trained network can be translated into exact circuit rules, with node-threshold bits expressible in graded modal logic for binary node features. Across seven graph classification datasets, LGGNN beats the compared self-explainable GNNs on average, achieving a mean test accuracy of 87.16%, above GIN's 86.74%. To summarize the circuit rules, we also fit shorter motif rules by tracing class votes to subgraphs. These motif rules agree with the model's predictions on 71.24%-100.00% of test graphs and achieve higher overall mean fidelity than the baselines.
