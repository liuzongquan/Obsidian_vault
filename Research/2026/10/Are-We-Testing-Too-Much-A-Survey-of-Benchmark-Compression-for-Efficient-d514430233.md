---
title: "Are We Testing Too Much? A Survey of Benchmark Compression for Efficient Evaluation of Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18248"
tags: ["基准压缩", "LLM评估", "综述"]
---

# Are We Testing Too Much? A Survey of Benchmark Compression for Efficient Evaluation of Large Language Models

综述119篇论文，提出LLM基准压缩分类体系，涵盖基准内、套件级和自适应评估方法。

[阅读原文](https://arxiv.org/abs/2610.18248)

## 内容

arXiv:2610.18248v1 Announce Type: new
Abstract: Benchmarks are essential for evaluating and improving large language models (LLMs). Yet many widely used benchmarks are redundant, making evaluation unnecessarily expensive. Benchmark compression lowers this cost by estimating full-benchmark scores and rankings from a partial evaluation. Research in this area has grown rapidly since 2024, but to our knowledge no survey has systematically organized its methods and findings. We review 119 papers to explain how methods choose what to evaluate, recover full-benchmark results, and verify their reliability. From this analysis, we develop a taxonomy covering compression within individual benchmarks, across benchmark suites, and during adaptive evaluation, together with work on redundancy and reliability. We compare their information needs, total costs, reliability checks, and limitations. Methods reduce evaluation costs by selecting representative subsets, using cheaper or reusable information, and testing adaptively, but risk poor coverage, inaccurate estimates, and sequential delays. The resulting taxonomy and practical guide help researchers choose, validate, and deploy methods for more efficient and reliable LLM evaluation.
