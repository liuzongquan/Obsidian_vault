---
title: "Batch-Paced: Fixed-Budget Batch Decoding in Discrete Diffusion Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17917"
tags: ["Batch-Paced", "扩散LM", "批量解码"]
---

# Batch-Paced: Fixed-Budget Batch Decoding in Discrete Diffusion Language Models

提出Batch-Paced免训练批量解码方法，联合分配计算预算，提升离散扩散LM批量质量。

[阅读原文](https://arxiv.org/abs/2610.17917)

## 内容

arXiv:2610.17917v1 Announce Type: new
Abstract: As generative language models become more capable and widely used, inference demand grows, making efficient serving increasingly important. Discrete diffusion language models (dLLMs) offer a promising path to more efficient inference through parallel token generation. Prior dLLM decoding methods, however, focus on improving inference efficiency for individual sequences. We formulate fixed-budget dLLM batch decoding and introduce Batch-Paced, a training-free method that jointly optimizes the allocation of decoding compute across requests to improve overall batch quality. Across two dLLM backbones, five benchmarks and their representative mixtures, Batch-Paced improves batch performance under matched budgets; gains generally grow with batch size and largely persist across decoding configurations. Analysis of requests' decoding trajectories suggests that these gains arise largely by raising the committed-token confidence of lower-confidence requests. We further show that Batch-Paced's batch decode time remains competitive and that adding a decoding-depth allowance during Batch-Paced decoding can shorten it further at a modest performance cost.
