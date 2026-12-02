---
title: "Direct, Proxy, or Joint? Tracing Compression-Induced Fairness Drift in LLMs with Harsanyi Interactions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01009"
tags: ["FairDrift", "Harsanyi交互", "压缩公平性"]
---

# Direct, Proxy, or Joint? Tracing Compression-Induced Fairness Drift in LLMs with Harsanyi Interactions

提出FairDrift用Harsanyi交互追踪LLM量化压缩后的公平性漂移，69个模型-数据集对中55%为代理漂移主导。

[阅读原文](https://arxiv.org/abs/2612.01009)

## 内容

arXiv:2612.01009v1 Announce Type: cross
Abstract: Large language models (LLMs) are quantized or pruned before deployment, and a compressed model ships if its accuracy barely changes. For tabular decisions such as recidivism prediction, standard fairness tests do not close this gap: the same compressed model can look fairer under a group-parity test and less fair under an attribute-swap test. We present FairDrift, which treats input attributes as players in a cooperative game and uses Harsanyi interactions to trace a fairness change to the attribute combinations behind it. With four prompts per record, FairDrift splits the change into three routes: sensitive attributes alone, task attributes acting as proxies, and both jointly. We show that swap-based tests cannot see the proxy route. Across 69 accuracy-passing model-dataset pairs from 3 LLM families, proxy drift outweighs sensitive drift in 55% of pairs, a noise-controlled Pair Ledger pinpoints the few attribute terms behind a change (such as age $\times$ race) with almost no false alarms on unchanged models, and models whose group parity barely moves still flip up to 9.7% of full-test decisions.
