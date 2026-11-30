---
title: "Lifted Model Construction under Approximate Commutativity"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.24713"
tags: ["ε-交换性", "提升推理", "概率推断"]
---

# Lifted Model Construction under Approximate Commutativity

针对学习参数导致的近似可交换因子，提出ε-交换性概念用于提升式模型构建，并给出近似误差的严格界，实验在更低运行时间下保持查询精度。

[阅读原文](https://arxiv.org/abs/2608.24713)

## 内容

arXiv:2608.24713v2 Announce Type: replace
Abstract: Lifted inference algorithms enable scalable probabilistic inference even for large object domains by leveraging the indistinguishability of objects in a probability distribution. An essential prerequisite for constructing a lifted representation is to identify commutative factors, i.e., functions whose output values are invariant under permutations of a subset of their input values, in a potential-based factorisation. In practice, however, parameters learned from data inevitably deviate even if associated objects are indistinguishable, causing their corresponding factors to be only approximately commutative instead of being exactly commutative. We address this problem by introducing the concept of {\epsilon}-commutativity, a relaxation of commutativity where output values are only approximately invariant under permutations of input values. Specifically, we show how {\epsilon}-commutativity can be exploited for lifted model construction, downstream probabilistic inference, and prove strict bounds on the induced approximation error, thereby ensuring the practical applicability of lifted model construction while maintaining highly accurate query results. These theoretical guarantees are confirmed empirically, demonstrating comparable query accuracy at lower runtime.
