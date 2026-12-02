---
title: "LASSI-Verify: Adaptive Empirical Verification of LLM-Generated Parallel Scientific Code Transformations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00686"
tags: ["LASSI-Verify", "科学代码验证", "等价性检验"]
---

# LASSI-Verify: Adaptive Empirical Verification of LLM-Generated Parallel Scientific Code Transformations

提出LASSI-Verify，用不变量断言、观测等价与蜕变关系验证LLM生成的并行科学代码，拒检13个缺陷。

[阅读原文](https://arxiv.org/abs/2612.00686)

## 内容

arXiv:2612.00686v1 Announce Type: new
Abstract: Large language models transform parallel scientific code faster than humans can review. Existing pipelines accept transformations that compile, run, and satisfy an LLM judge, none of which provides evidence for behavior preservation, while whole-program formal proof remains impractical for kernels lacking formal specifications. We present LASSI-Verify, a work-in-progress adaptive empirical verification framework treating the source's observable behavior as its specification and grounding acceptance in three tiers: invariant assertions, observational equivalence, and metamorphic relations. A seeded witness chain, added after observing LLMs delete timed work to fabricate speedups, supplies iteration-integrity evidence toward operational equivalence, and every failure doubles as a repair signal. Because a verifier must itself be verified, we grade benchmark checks before trusting them as oracles. In preliminary results, the framework rejected all 13 oracle-detected defects across 350 self-corrected variants of 16 HeCBench CUDA kernels, while an LLM judge, reasoning over code text and output rather than executed state, accepted three.
