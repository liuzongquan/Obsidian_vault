---
title: "Can KV Cache Be Reused Across Model Updates? A DeepSeek-V4-Flash Case Study"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.14051"
tags: ["KV缓存复用", "DeepSeek-V4", "TTFT"]
---

# Can KV Cache Be Reused Across Model Updates? A DeepSeek-V4-Flash Case Study

研究跨版本KV缓存复用，DeepSeek-V4-Flash案TTFT加速2.10-5.08倍，保真度随前缀变长下降。

[阅读原文](https://arxiv.org/abs/2611.14051)

## 内容

arXiv:2611.14051v1 Announce Type: cross
Abstract: Reusing key--value (KV) caches across language model updates could avoid repeated computation of shared context, but changes in model weights raise a fundamental question about what these caches preserve. We investigate direct cache reuse across four model updates, with a detailed study of DeepSeek-V4-Flash to Flash-0731. Our central finding is that caches can retain useful task information without faithfully reproducing the updated model's behavior. Retrieval accuracy varies substantially across updates, ranging from near-native performance to large losses. With source caches already available, reuse achieves median time-to-first-token speedups of $2.10$--$5.08\times$ on three longer-prefix QA benchmarks. To characterize the behavioral differences behind these outcomes, we introduce Functional Cache Divergence, which compares next-token distributions under reused and native caches. Direct KV cache reuse better preserves native model behavior in natural-text continuation, whereas compatibility degrades with increasing prefix length in single-token retrieval tasks. Answer-margin analyses help explain how correct retrieval decisions survive substantial internal state changes. Yet even agreement on the first generated token does not ensure agreement in answer content or stopping behavior. These findings establish task utility and fidelity to native inference as distinct criteria for evaluating cross-version KV cache reuse.
