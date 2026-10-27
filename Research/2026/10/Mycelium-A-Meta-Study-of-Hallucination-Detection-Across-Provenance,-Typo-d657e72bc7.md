---
title: "Mycelium: A Meta-Study of Hallucination Detection Across Provenance, Typology, and Granularities"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33608"
tags: ["幻觉检测", "评测溯源"]
---

# Mycelium: A Meta-Study of Hallucination Detection Across Provenance, Typology, and Granularities

论文将幻觉检测视为受基准条件影响的测量问题，从溯源、类型学与粒度三轴梳理现有基准，分析评测设定如何塑造任务，并提出Span Coverage F1指标。

[阅读原文](https://arxiv.org/abs/2610.33608)

## 内容

arXiv:2610.33608v1 Announce Type: new
Abstract: Hallucination detection is increasingly important for evaluating and deploying large language models. However, existing methods are often compared across benchmarks that define and measure hallucination in substantially different ways, making reported scores difficult to interpret across settings. We study hallucination detection as a benchmark-conditioned measurement problem and organize existing benchmarks along three axes: provenance, which describes how model outputs and evidence conditions are obtained; typology, which captures the factuality and faithfulness failures represented by benchmark labels; and granularity, which specifies the unit at which hallucinations are annotated, predicted, and evaluated. Using this framework, we analyze how benchmark construction, annotation, and evaluation choices shape the underlying prediction task, and relate detector mechanisms and assumptions to the settings in which their performance is measured. We also examine span-level evaluation, where variation in annotation boundaries can substantially affect reported results, and propose Span Coverage F1 as a complementary containment-based metric. Our analysis clarifies what detector scores capture, highlights limitations of cross-benchmark comparisons, and motivates more explicit evaluation of generalization across benchmark conditions.
