---
title: "Efficiently Representing Algorithms With Chain-of-Thought Transformers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.19697"
tags: ["CoT", "Word RAM", "Transformer理论"]
---

# Efficiently Representing Algorithms With Chain-of-Thought Transformers

论文证明链式思维Transformer可在多对数开销内高效模拟Word RAM算法，覆盖三种Transformer设定。

[阅读原文](https://arxiv.org/abs/2606.19697)

## 内容

arXiv:2606.19697v2 Announce Type: replace-cross
Abstract: The increasing popularity of reasoning models -- language models that output a series of reasoning or thought tokens before producing an answer -- is justified, in part, by theoretical results showing that chain-of-thought (CoT) transformers can simulate Turing machines, and thus perform arbitrary computation. However, the Turing machine, while suitable for complexity-theoretic analysis, is not convenient, intuitive, or efficient for discussing algorithms. Algorithms are typically designed and analyzed at a higher level of abstraction, captured by the Word RAM model with random-access memory and unit-cost operations on $O(\log n)$-bit words. As a result, Word RAM algorithms can be substantially more efficient than their Turing machine counterparts, raising the question: Can CoT transformers efficiently simulate Word RAM algorithms? For instance, can they sort $n$ items in $O(n \log n)$ steps or run Dijkstra's algorithm in $O(E + V \log V)$ steps? We answer affirmatively for three types of transformers, up to poly-logarithmic overhead. We first establish this for fixed-precision transformers with poly-logarithmic width and rightmost unique hard attention, then strengthen the result to two more practical settings with fixed width and log-precision: continuous CoT, where reasoning takes the form of vectors rather than tokens, and a hybrid architecture in which transformer layers sit atop a recurrent (linear RNN) layer. In all three cases, we find that CoT can efficiently simulate any Word RAM algorithm with only a poly-logarithmic overhead in $n$. This overhead reduces to log-square when the Word RAM has a "flat" instruction set, and only logarithmic for multiplication-free flat instructions -- in stark contrast to known CoT simulations of Turing machines, which require quadratic overhead over Word RAM.
