---
title: "Fewer Bits, More Tries: Recovering Capability Under Memory Constraints"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15372"
tags: ["验证重试", "内存约束", "代码生成"]
---

# Fewer Bits, More Tries: Recovering Capability Under Memory Constraints

研究内存约束下用小模型多次并行生成并以测试筛选，7B八次尝试在MBPP+媲美32B且内存更省、速度更快。

[阅读原文](https://arxiv.org/abs/2610.15372)

## 内容

arXiv:2610.15372v1 Announce Type: new
Abstract: Large language models are generally more capable than smaller ones, but their memory requirements can make local deployment difficult. We ask whether part of this capability gap can instead be recovered by running a smaller or more compressed model multiple times and selecting among its outputs using public or model-generated tests. Single-user local inference can leave hardware underutilized, allowing parallel candidate generation to trade additional test-time computation for accuracy at modest latency cost. Across four code-generation benchmarks, verified retry recovers substantial accuracy lost to model size or compression. A 7B Qwen model with eight parallel attempts essentially matches a 32B model on MBPP+ and exceeds it on the other three benchmarks, while using about $4\times$ less model memory, running up to $6\times$ faster, and using less energy, as measured on Nvidia GPU. We observe similar tradeoff across model sizes, compression levels and hardware choices, although exact benefit depends on the hardware profile and problem setting. These results show that model capacity can be traded for verified test-time computation when correct solutions remain reachable within a modest retry budget.
