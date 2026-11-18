---
title: "DiagTrace: An Interactive Benchmark for Clinical Decision Making"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22009"
tags: ["DiagTrace", "临床诊断", "交互式基准"]
---

# DiagTrace: An Interactive Benchmark for Clinical Decision Making

发布基于PMC病例报告的交互式诊断基准DiagTrace，含八专科510个案例，通过主动索取信息评估LLM重建诊断轨迹的对齐度与效率。

[阅读原文](https://arxiv.org/abs/2611.22009)

## 内容

arXiv:2611.22009v1 Announce Type: cross
Abstract: Large language models (LLMs) have shown strong performance on medical question answering and diagnostic reasoning benchmarks. However, existing evaluations typically provide all patient information upfront and assess only the final diagnosis or rationale. This setup ignores the need to acquire diagnostic evidence incrementally from incomplete information in real-world diagnosis. To bridge this gap, we introduce DiagTrace, a source-grounded benchmark for evaluating whether LLMs can reconstruct the documented diagnostic trajectory through interactive information seeking. Each benchmark instance is built from a PubMed Central case report and includes an initial presentation, an event bank, a clinical course, and diagnostic references. DiagTrace contains 510 cases across eight specialties, with 225 used to evaluate four LLMs on clinical-course alignment, interaction quality, and efficiency. Results reveal trade-offs in coverage, source-consistent ordering, and turn use.
