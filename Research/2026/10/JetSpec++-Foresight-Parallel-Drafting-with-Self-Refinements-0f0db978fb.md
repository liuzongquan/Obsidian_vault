---
title: "JetSpec++: Foresight Parallel Drafting with Self Refinements"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19792"
tags: ["JetSpec++", "投机解码", "前瞻并行起草"]
---

# JetSpec++: Foresight Parallel Drafting with Self Refinements

提出JetSpec++，结合块内自精修、块间前瞻起草与流水线式起草验证，相对自回归解码最高7.45倍加速、相对DSpark 1.54倍，单请求GB200上达1361 token/秒。

[阅读原文](https://arxiv.org/abs/2610.19792)

## 内容

arXiv:2610.19792v1 Announce Type: new
Abstract: Speculative decoding's effectiveness is governed by two quantities: the acceptance rate of drafted tokens and the cost of producing them. We show the two objectives can be co-optimized with algorithm-system co-design, and present JetSpec++, which retains a strong learned draft model while hiding its cost almost entirely. JetSpec++ combines three components: intra-block self refinement, which trains the draft model to iteratively correct its own parallel predictions within a block of tokens; inter-block foresight drafting, which begins the next block before the current one is verified; and pipelined drafting and verification, which overlaps the two stages so drafting's marginal wall-clock cost approaches zero. In comparison with state-of-the-art speculative decoding methods, JetSpec++ attains a wall-clock speedup of up to $7.45\times$ over autoregressive (AR) decoding and $1.54\times$ over DSpark, with up to 1,361 tokens per second for a single request on GB200, and an average acceptance length of 8.94 across seven benchmarks, while preserving the target model's output distribution. Our code and models are available at https://github.com/hao-ai-lab/JetSpec.
