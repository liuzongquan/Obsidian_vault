---
title: "Less Fusion, Same Action: Revisiting Redundant Connectivity in Mixture-of-Transformer based Robot Policy Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37247"
tags: ["MoT策略", "专家连接剪枝", "KV缓存"]
---

# Less Fusion, Same Action: Revisiting Redundant Connectivity in Mixture-of-Transformer based Robot Policy Models

系统研究混合Transformer机器人策略的专家连接冗余，发现早期层集中融合的结构可保持任务成功率并降低参数、显存与单块延迟。

[阅读原文](https://arxiv.org/abs/2611.37247)

## 内容

arXiv:2611.37247v2 Announce Type: replace-cross
Abstract: Mixture-of-Transformers (MoT) robot policies typically maintain dense expert connectivity across network depth, yet it remains unclear how much of this connectivity is actually necessary for downstream adaptation. We conduct a systematic empirical study of expert connectivity redundancy by sparsifying pretrained MoT policies during fine-tuning across multiple architectures and robot manipulation benchmarks. We find that substantial portions of dense expert connectivity can be removed while largely preserving downstream performance, and that different sparse masks with matched budgets achieve similar results, suggesting that no particular subset of expert connections is uniquely indispensable. Motivated by this flexibility, we introduce a structured pruning pattern that concentrates cross-expert connectivity in the early layers of the network. Using early-half fusion as a representative configuration, this design maintains comparable task success while enabling practical deployment simplifications, including truncation of unused conditioning layers and reduction of historical KV-cache storage in autoregressive policies. Deployment measurements further show reductions in loaded parameters, GPU memory, and per-chunk latency. Together, our results suggest that dense expert connectivity in pretrained MoT robot policies is substantially redundant, and that structured pruning provides a simple path toward more efficient deployment without training a new model from scratch.
