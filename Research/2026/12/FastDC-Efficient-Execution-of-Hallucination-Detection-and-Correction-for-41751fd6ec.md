---
title: "FastDC: Efficient Execution of Hallucination Detection and Correction for Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39311"
tags: ["FastDC", "幻觉检测", "推理服务"]
---

# FastDC: Efficient Execution of Hallucination Detection and Correction for Large Language Models

提出FastDC推理服务系统，复用相同前缀计算并做推测式校验，短答案吞吐提升1.55倍、平均完成时间降34.4%。

[阅读原文](https://arxiv.org/abs/2611.39311)

## 内容

arXiv:2611.39311v1 Announce Type: new
Abstract: Detecting hallucinations and other errors in LLM-generated responses is essential for accuracy-critical applications, such as financial analysis and healthcare. Sampling-based hallucination detection and evidence-based correction turn a single answer into a pipeline of interdependent language-model calls. However, the evaluation and verification required by these workflows increase the cost and latency of producing a final answer, motivating more efficient execution. This pipeline contains two useful forms of redundancy: independently sampled responses can share identical token prefixes, while corrections often retain portions of the original answer. We present FastDC, an inference serving system for efficient execution of hallucination detection and correction. It shares model computation across identical prefixes during detection and query generation, and verifies existing text as speculative candidates during correction. FastDC overlaps correction checks while preserving revision order and separates attention execution to reduce interference with detection. Experiments with Qwen2.5-14B demonstrate $1.55\times$ and $1.22\times$ throughput speedups for short and long answers, respectively. Mean job completion time falls by 34.4% and 18.4%, and GPU execution time by 36.2% and 25.7%, respectively.
