---
title: "More Bang for the Buck: Improving the Inference of Large Language Models at a Fixed Budget using Reset and Discard (ReD)"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.21522"
tags: ["ReD", "推理预算", "推理成本"]
---

# More Bang for the Buck: Improving the Inference of Large Language Models at a Fixed Budget using Reset and Discard (ReD)

提出Reset-and-Discard查询方法，在固定预算下提升coverage@cost并减少达到目标覆盖所需token。

[阅读原文](https://arxiv.org/abs/2601.21522)

## 内容

arXiv:2601.21522v4 Announce Type: replace-cross
Abstract: The performance of large language models (LLMs) on verifiable tasks is usually measured by pass@k, the probability of solving a problem correctly at least once in k trials. At a fixed budget, a more suitable metric is coverage@cost, the average number of unique problems solved as a function of the total number of attempts. We connect the two metrics and show that the empirically-observed power-law behavior in pass@k leads to a sublinear growth of the coverage@cost (diminishing returns). To solve this problem, we propose Reset-and-Discard (ReD), a query method of LLMs that increases coverage@cost for a given budget, regardless of the pass@k form. Moreover, given a pass@k, we can quantitatively predict the savings in the total number of attempts using ReD. If pass@k is not available for the model, ReD can infer its power-law exponent. Experiments across coding (HumanEval), math (GSM8K), and reasoning (MMLU-Pro) benchmarks, as well as real GitHub issues solved by a coding agent (SWE-bench Lite), demonstrate that ReD substantially reduces the required attempts, tokens, and USD cost to reach a desired coverage, while also offering an efficient way to measure inference power-laws. ReD's advantage is maintained for imperfect verifiers.
