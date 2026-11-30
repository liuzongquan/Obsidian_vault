---
title: "Ternix: Learning and Deploying Ternary Language Models with Shared Scaling"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36480"
tags: ["Ternix-9B", "三值量化", "CPU推理"]
---

# Ternix: Learning and Deploying Ternary Language Models with Shared Scaling

发布三值语言模型Ternix-9B，2.53GB执行权重，笔记本CPU解码32.19 token/s，平均分达BF16教师76.9%。

[阅读原文](https://arxiv.org/abs/2611.36480)

## 内容

arXiv:2611.36480v1 Announce Type: cross
Abstract: Demand for running large language models (LLMs) on edge devices has continued to grow recently. CPU-centric deployment extends on-device intelligence to hardware without dedicated GPUs, as CPUs are the most ubiquitous processors across these systems. We present Ternix-9B, which jointly learns ternary connections and shared group and source scales across all text parameters through online distillation from Qwen3.5-9B. To improve CPU inference efficiency, we combine compact weight encoding, table-lookup computation, and parallel scheduling. Evaluations across seven full benchmarks and nine x86 and ARM CPUs show that Ternix-9B achieves a 50.16% mean score (76.9% of the BF16 teacher) with a 2.53 GB CPU execution weight file, while decoding at 32.19 tokens/s on an Intel Core Ultra 5 laptop and 51.85 tokens/s on Apple M6.
