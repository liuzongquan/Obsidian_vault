---
title: "CivicBench: A Benchmark and Memory Framework for Web-Based Civic Data Analytics"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01145"
tags: ["CivicBench", "政务数据", "任务状态记忆"]
---

# CivicBench: A Benchmark and Memory Framework for Web-Based Civic Data Analytics

发布CivicBench含400个政务数据分析任务，并提出Task-State Memory让结论可溯源。

[阅读原文](https://arxiv.org/abs/2611.01145)

## 内容

arXiv:2611.01145v1 Announce Type: new
Abstract: Municipalities publish service requests, geographic boundaries, weather observations, demographic estimates, and operational guidance through independently maintained Web portals. Civic analysis must combine these sources while preserving their schemas, source links, spatial and temporal scopes, and interpretive limits. Tool-using language agents can perform this integration, but existing task benchmarks rarely test whether a computed claim remains supported by the records used. We present CivicBench, a 400-task benchmark over four cities and two years that materializes civic Web data into frozen bundles for reproducible evaluation. Executable contracts score computation, source linkage, coverage, scope, qualified answers, and refusal when the requested conclusion is not supported. We also introduce Task-State Memory (TSM), which compiles tool observations into typed assertions, reconciles records only within compatible scopes, and retrieves a bounded state organized around unresolved constraints. Across nine completed model pairs, eight yield positive mean-score differences with 95\% semantic-contract-cluster bootstrap intervals excluding zero; the ninth interval crosses zero. The benchmark and memory framework make the records behind a claim inspectable at the point of decision.
