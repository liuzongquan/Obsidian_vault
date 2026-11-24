---
title: "Matching the Training-Time Weight Rule in Inference-Time Expert Deactivation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05804"
tags: ["专家停用", "MoE", "权重归一化"]
---

# Matching the Training-Time Weight Rule in Inference-Time Expert Deactivation

比较MoE专家停用的四种处理方式，证明与训练期权重规则匹配可避免困惑度爆炸。

[阅读原文](https://arxiv.org/abs/2611.05804)

## 内容

arXiv:2611.05804v2 Announce Type: replace-cross
Abstract: The performance impact of expert deactivation depends on both the disabled set and the routing and weighting of the remaining experts. We compare removal, freezing, remaining-expert renormalization, and unnormalized re-routing on identical disabled sets across five instruction-tuned checkpoints from four model families, with a base OLMoE checkpoint as an additional comparison. A weight-sum model separates the loss of disabled contributions from changes in expert-branch scale and predicts the highest-loss implementation from the training-time weight rule, with remaining-expert renormalization for raw-probability models and unnormalized re-routing for normalized-weight models. All five checkpoints match this prediction. Matched survivor sets isolate weight handling. On one DeepSeek-V2-Lite disabled set, freezing yields a perplexity of 17.21 while renormalization yields 258,621.64. At 50 per cent deactivation using activation-based selection, perplexity reaches 1.4 to 73 times the intact baseline under the training rule and 14 to 28,740 times the baseline under a rule mismatch. The same model extends to inference-time width, where the penalty from additional renormalization grows as the number of active experts decreases, and OLMoE exhibits this trend. Multiple-choice and free-form evaluations separate likelihood collapse from answer accuracy and reveal differences in generation behavior. Training-time weight rules are therefore a practical reference for expert pruning, offloading, and width adjustment.
