---
title: "Causal Semantic Communications via Constructive Abstractions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05427"
tags: ["因果语义通信", "线性因果抽象", "信息瓶颈"]
---

# Causal Semantic Communications via Constructive Abstractions

提出基于构造性线性因果抽象的因果语义通信编码，在分布偏移与隐混杂下可泛化，而传统信息瓶颈失效。

[阅读原文](https://arxiv.org/abs/2612.05427)

## 内容

arXiv:2612.05427v1 Announce Type: cross
Abstract: Semantic Communications (SC) prioritize the trans- mitted information by its relevance to the recipient rather than by bit-level fidelity. The Information Bottleneck (IB) formalizes the principle of relevance with respect to a target variable, but cannot distinguish causal effects from spurious correlations. This limitation becomes critical when the receiver must reason about, or intervene on, a target variable rather than merely predict it. To address this limitation, we propose Causal Semantic Communication (CSC), a source-coding scheme grounded in the Constructive Linear Causal Abstraction (CLCA) framework. Exploiting interventional regimes, CSC learns in closed-form a CLCA that preserves the causal mechanism governing the target variable, while compressing the fine-grained model to be transmitted over a noisy wireless channel. Applied to a control task on synthetic data, CSC generalizes under distribution shifts and hidden latent confounders, while canonical IB fails. This highlights the benefit of moving beyond purely associational, prediction-oriented source compression in SC systems.
