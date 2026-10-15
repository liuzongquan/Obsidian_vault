---
title: "DAGFormer: Global Topology Prediction for Transformer Cross-Layer Connections"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19625"
tags: ["DAGFormer", "跨层连接", "拓扑预测器"]
---

# DAGFormer: Global Topology Prediction for Transformer Cross-Layer Connections

提出DAGFormer，由联合训练的拓扑预测器基于输入token一次性规划全模型跨层连接，在75M至1B参数上比标准Transformer降低WikiText-2困惑度17-25%，1B模型5B token训练即超过10B token的基线。

[阅读原文](https://arxiv.org/abs/2610.19625)

## 内容

arXiv:2610.19625v1 Announce Type: new
Abstract: We propose DAGFormer, a Transformer language model whose cross-layer connections are planned by a jointly trained topology predictor. Beyond the residual connections in a standard Transformer, DAGFormer adds direct connections from earlier layers to later ones, and the predictor controls the strength of every connection based on input tokens. Unlike existing cross-layer routing architectures, which set each layer's connections separately, DAGFormer plans the routing of the whole model at once. On matched OLMo-2 pairs from 75M to 1B parameters, DAGFormer lowers WikiText-2 perplexity by 17% to 25% over the vanilla Transformer, and a 1B DAGFormer trained on 5B tokens outperforms the vanilla model trained on 10B. Against four routing baselines with the same data and budget, it reaches the lowest perplexity at 75M, 300M and 1B. The gain carries over to 13 commonsense, science, reading and math evaluation tasks (2.0 to 2.5 points higher mean accuracy at 300M and 1B) and to instruction finetuning (63% to 70% AlpacaEval win rate against the vanilla Transformer, leading every routing baseline), and under structured pruning DAGFormer degrades the least in five of six settings.
