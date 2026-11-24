---
title: "Grammar Sparsity Sets How Transformers Learn Random Languages"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29692"
tags: ["随机语言模型", "语法稀疏", "Transformer"]
---

# Grammar Sparsity Sets How Transformers Learn Random Languages

在受控随机语法上发现稀疏度决定Transformer学习语言的顺序与速度指数。

[阅读原文](https://arxiv.org/abs/2611.29692)

## 内容

arXiv:2611.29692v1 Announce Type: new
Abstract: We study language acquisition by transformers trained on the Random Language Model: a synthetic hierarchical grammar with random production rules, whose sparsity is controlled by a single parameter and whose conditional entropies are known exactly. On depth-two grammars, we find that sparsity sets both the order and the speed of learning. Dense grammars are learnt one level at a time: a token is predicted from its sibling after $t\propto V$ steps and from the full context only after $t\propto V^{3}$, so the two stages are separated by a plateau that widens with $V$. Sparse grammars are learnt all at once, at $t\propto\sqrt V$, with a smaller exponent than even the first stage of a dense one. The exponents $1$ and $1/2$ already appear at depth one, where we derive them for a linear model trained with Adam.
