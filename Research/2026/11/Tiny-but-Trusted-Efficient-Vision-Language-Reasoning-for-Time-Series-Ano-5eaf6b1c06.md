---
title: "Tiny but Trusted: Efficient Vision-Language Reasoning for Time-Series Anomaly Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.30344"
tags: ["时序异常检测", "VLM微调", "+23.87pp"]
---

# Tiny but Trusted: Efficient Vision-Language Reasoning for Time-Series Anomaly Detection

构建VisAnomBench并微调出VisAnomReasoner，时序异常检测精确率与F1分别至少提升21.23与23.87个百分点。

[阅读原文](https://arxiv.org/abs/2605.30344)

## 内容

arXiv:2605.30344v3 Announce Type: replace
Abstract: Recent advances in Vision--Language Models (VLMs) have achieved impressive performance across many tasks, yet prior studies report unsatisfactory performance when applying large language or multimodal models to finding abnormal patterns in sequential data. Public anomaly detection benchmarks typically provide interval annotations but not natural-language rationales, making it difficult to fine-tune VLMs to produce grounded, interpretable decisions. To address this gap, we construct VisAnomBench, a curated benchmark built from public time-series datasets and augmented with high-quality anomaly explanations selected from multiple large VLMs using fine-grained, task-specific rewards. Through fine-tuning on this benchmark, we develop VisAnomReasoner, a parameter-efficient VLM for time-series anomaly detection. Results on VisAnomBench show that VisAnomReasoner achieves more accurate anomaly localization and consistently outperforms all baselines, with improvements of at least 21.23 and 23.87 percentage points in precision and F1, respectively. Additional experiments on the TSB-AD-U benchmark demonstrate strong cross-benchmark generalization, with VisAnomReasoner improving precision and F1 by 9.57 and 13.39 percentage points, respectively.
