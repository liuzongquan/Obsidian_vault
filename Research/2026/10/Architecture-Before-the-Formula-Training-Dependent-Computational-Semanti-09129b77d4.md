---
title: "Architecture Before the Formula: Training-Dependent Computational Semantics in Transformers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2601.11618"
tags: ["深度学习外在论", "计算语义", "Transformer"]
---

# Architecture Before the Formula: Training-Dependent Computational Semantics in Transformers

从深度学习外在论出发发展表征计算方法，分析PreNorm Transformer中架构与训练依赖的计算等价性。

[阅读原文](https://arxiv.org/abs/2601.11618)

## 内容

arXiv:2601.11618v4 Announce Type: replace-cross
Abstract: An operation's input-output function does not, by itself, determine its computational role within a represented process. That role also depends on the processes producing its inputs and receiving its outputs, a philosophical stance termed deep learning externalism (DLE). We develop a mathematical account of represented computation that distinguishes functional equivalence, retained predecessor distinctions, restricted receiver capability, and context-dependent effective architectures. The resulting equivalences depend on which computational relations a scientific description must preserve. We prove that two injective producer contexts can preserve every predecessor distinction while changing whether fixed local and attention receiver families are equivalent.
We investigate these relations in a dimension-labelled PreNorm Transformer and their evolution under training. Residual bypasses restrict complete-state information identifications to two merges per block, while finer branches can change receiver accessibility. Exact gradient-descent models yield covariance-dependent geometric attenuation under learned producer routing and algebraic $(t^{-1/2})$ attenuation under Q/K-softmax training, with optimal bounded-receiver recovery errors derived in both cases. Coupled producer-attention dynamics establish how learning jointly reorganizes the presented features and receiver allocation. Finally, present functional or receiver-profile equivalence need not determine future behavior under an optimizer. In an input-conditioned attention model, two accessibility measurements form an exact reduced predictive state, whereas one alone does not.
