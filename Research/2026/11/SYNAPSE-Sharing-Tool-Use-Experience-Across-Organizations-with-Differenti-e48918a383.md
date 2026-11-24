---
title: "SYNAPSE: Sharing Tool-Use Experience Across Organizations with Differential Privacy"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.00911"
tags: ["SYNAPSE", "差分隐私", "工具检索"]
---

# SYNAPSE: Sharing Tool-Use Experience Across Organizations with Differential Privacy

提出跨组织差分隐私共享工具使用经验，TOUCAN上Hit@5由32.3%升至57.2%。

[阅读原文](https://arxiv.org/abs/2602.00911)

## 内容

arXiv:2602.00911v3 Announce Type: replace
Abstract: An agent with a large tool catalog first retrieves a few candidate tools for each request. Examples of how people used each tool help this step, but usage records are private and stay with the organizations that hold them. We present SYNAPSE, a way for organizations to share tool-use experience without sharing records. They jointly train a request generator under differential privacy (DP) and release noisy per-tool usage counts, which set how many requests the generator writes for each tool. The generated requests become each tool's usage field in a shared index, scored beside public documentation. For fixed scoring settings, each release is record-level DP if its noise stays secret, at least three of five clients are honest and secure aggregation holds; choosing the settings on a second release doubles the budget. Our benchmark simulates the mechanism with public noise and five clients drawn from one pool, so it measures utility, not privacy. On TOUCAN, a catalog of real tools with model-written requests, at $\varepsilon = 4$ with the Jina encoder, Hit@5 on test queries whose correct tools have usage records rises from 32.3% with documentation alone to 57.2%. Gains are smaller with a second encoder and on a second catalog, APIBench. On these queries the privately trained generator beats a public generator given the same request counts, and on TOUCAN it also beats public documentation expansion. In post hoc tests, adding the noisy counts to the public generator's requests beats SYNAPSE on the same queries. Tools without usage records lose about two points on TOUCAN, a loss our intervals cannot bound within two points.
