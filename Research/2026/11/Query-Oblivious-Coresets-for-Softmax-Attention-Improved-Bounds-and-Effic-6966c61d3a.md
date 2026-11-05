---
title: "Query-Oblivious Coresets for Softmax Attention: Improved Bounds and Efficient Constructions"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.06327"
tags: ["coreset", "softmax注意力", "理论界"]
---

# Query-Oblivious Coresets for Softmax Attention: Improved Bounds and Efficient Constructions

研究softmax注意力的query-oblivious coreset，改进理论界并给出高效随机构造。

[阅读原文](https://arxiv.org/abs/2609.06327)

## 内容

arXiv:2609.06327v3 Announce Type: replace-cross
Abstract: A query-oblivious coreset for a softmax-attention head is a subset of the key--value pairs whose attention output is within $\varepsilon$ of the full one for every query in a ball. With $\rho$ the query radius times the centred key radius, we build such coresets of size $O(e^{\rho}(\sqrt{d\_v}+\sqrt{d\_k\log(1+\rho)})/\varepsilon)$ in randomised polynomial time, improving the existential $O(\sqrt d\,e^{\rho+\frac12\log\rho+o(\log\log\rho)}/\varepsilon)$ of Liberty, Andoni and Kleiner to within $\sqrt{\log(1+\rho)}$ of their $\Omega(\sqrt d\,e^{\rho}/\varepsilon)$ lower bound: a spherical lift of both balls into one exponential-kernel instance admits the Bozzai--Rothvoss chaining bound, and Chevet's inequality splits key from value dimension. A sampling cap $O(e^{2\rho}/\varepsilon^{2})$ completes the envelope, and in fixed dimension Tai's diameter-free bound removes the logarithm. A census of every head of Qwen2.5-7B-Instruct and Llama-3.1-8B-Instruct finds $\rho\ge24.100$, so every whole-ball bound with a factor $e^{\rho}/\varepsilon$ prescribes a coreset larger than the cache: the algorithmic contribution is asymptotic on these models.
