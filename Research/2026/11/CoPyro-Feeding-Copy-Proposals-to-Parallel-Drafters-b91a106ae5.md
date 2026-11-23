---
title: "CoPyro: Feeding Copy Proposals to Parallel Drafters"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27217"
tags: ["CoPyro", "投机解码", "并行草稿"]
---

# CoPyro: Feeding Copy Proposals to Parallel Drafters

将n-gram复制的token送入并行草稿模型，Qwen3-4B八个基准接受长度提升2.19-5.08%。

[阅读原文](https://arxiv.org/abs/2611.27217)

## 内容

arXiv:2611.27217v1 Announce Type: new
Abstract: Speculative decoding accelerates language generation by letting a target model verify several draft tokens in one forward pass. Earlier neural drafters such as EAGLE extend each candidate sequence one token at a time. Recent work has turned to parallel drafters such as DFlash, which predict a whole block at once. Another approach uses n-gram retrieval to find an earlier occurrence of the current context suffix and copy the tokens that followed it directly into the draft. We introduce CoPyro, which feeds these copied tokens into a parallel drafter in place of masks. The drafter learns from context which tokens to keep and which to revise as it predicts the block in its usual forward pass. Across eight benchmarks on Qwen3-4B, CoPyro improves overall acceptance length for all four parallel drafters tested, with gains of 2.19-5.08% when trained on 100K samples. With DFlash trained on 710K samples, overall gains range from 1.08% to 2.00% across the tested model sizes and temperatures. Code generation benefits most in both settings. On Qwen3-8B, processing the proposals adds an average of 0.24 ms per decoding round in Transformers.
