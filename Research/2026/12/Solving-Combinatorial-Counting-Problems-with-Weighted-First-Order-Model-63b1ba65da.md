---
title: "Solving Combinatorial Counting Problems with Weighted First-Order Model Counting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.24845"
tags: ["Cofola", "WFOMC", "组合计数"]
---

# Solving Combinatorial Counting Problems with Weighted First-Order Model Counting

提出声明式组合计数语言Cofola并编译为加权一阶模型计数，695个实例中675个在100秒内求解。

[阅读原文](https://arxiv.org/abs/2605.24845)

## 内容

arXiv:2605.24845v2 Announce Type: replace
Abstract: Combinatorial counting asks how many structures satisfy a specification of dependent choices and constraints, underpinning tasks from assignment counting to probabilistic inference. Manual derivations are fragile when specifications change, and large language models offer no guarantee of correctness, motivating declarative methods that compute exact counts automatically. Weighted first-order model counting (WFOMC), originally developed for statistical relational inference, provides a natural foundation by expressing relational constraints uniformly in first-order logic. Its lifted algorithms exploit exchangeable domain elements to count without full grounding, running in polynomial time in the domain size for fixed sentences in tractable fragments. Bridging high-level specifications to these reusable WFOMC algorithms, however, requires a count-preserving translation handling multiplicities, redundant representations, and dependent choices. We introduce Cofola, a declarative language for combinatorial counting over sets, bags, tuples, sequences, partitions, and compositions, with backend-independent joint counting semantics. We compile Cofola into symbolic WFOMC via relational encodings, polynomial weights, and decoding rules, proving exact count preservation on a supported fragment under exact symbolic computation. For multiset scalability, we introduce an optional exchangeable bag factorization that shares multiplicity symbols across interchangeable entities while provably preserving counts. Across 695 real, synthetic, and growing-domain instances, our WFOMC pipeline solves 675 within a 100-second limit per run, outperforming four alternative counting pipelines. In a controlled ablation, bag factorization raises coverage from 13 to all 32 expanded multi-type bag instances.
