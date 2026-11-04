---
title: "Amortized Nonlinear Variable Selection with Prior-Data Fitted Networks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04848"
tags: ["MambaPFN", "变量选择", "PFN"]
---

# Amortized Nonlinear Variable Selection with Prior-Data Fitted Networks

提出基于先验数据拟合网络的MambaPFN做模型无关非线性变量选择，预训练后免更新，Facebook评论数据上优于基线约20%。

[阅读原文](https://arxiv.org/abs/2611.04848)

## 内容

arXiv:2611.04848v1 Announce Type: new
Abstract: Variable selection is an important task for interpreting potentially complex systems in fields such as biology, business, and sociology. The importance of variable selection has attracted considerable attention in statistics and machine learning. In this paper, we are mainly interested in model-agnostic variable selection for identifying variables that have general nonlinear dependence on the response. We propose MambaPFN, short for Model-Agnostic Markov BlAnket selection with Prior-data Fitted Networks, which is built upon the Transformer, a building block of many popular large language models. Specifically, we consider a functional-mapping perspective on variable-selection learning, in which the Transformer is treated as a learnable mapping from a dataset to its relevant variables. To learn this mapping, MambaPFN introduces three new components: (i) a faithful, rich, and scalable scheme for generating pretraining data, (ii) an objective that targets each variable's posterior inclusion probability, and (iii) a modified Transformer architecture tailored to variable selection. Once pretrained, MambaPFN is applied to new datasets without parameter updates. Empirically, MambaPFN achieves desirable variable-selection performance in simulation studies and exhibits a scaling law---more pretraining datasets and larger models can continuously improve its performance. Applied to a Facebook comments dataset, MambaPFN selects the fewest variables and achieves the highest computational efficiency and predictive performance, improving upon the best baselines by about 20%.
