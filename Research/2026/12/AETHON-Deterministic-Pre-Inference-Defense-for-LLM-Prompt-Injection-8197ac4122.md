---
title: "AETHON: Deterministic Pre-Inference Defense for LLM Prompt Injection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02318"
tags: ["AETHON", "提示注入", "分布漂移"]
---

# AETHON: Deterministic Pre-Inference Defense for LLM Prompt Injection

评估确定性预推理提示注入防御AETHON，域内AUROC 0.95但分布漂移下外部宏AUROC降至0.55。

[阅读原文](https://arxiv.org/abs/2612.02318)

## 内容

arXiv:2612.02318v1 Announce Type: cross
Abstract: Pre-inference defenses provide a lightweight and model-agnostic approach to mitigating prompt injection attacks in Large Language Model (LLM) applications. However, their practical reliability depends not only on detecting adversarial inputs, but also on preserving legitimate requests across heterogeneous data distributions. This paper investigates this challenge through AETHON, a deterministic pre-inference middleware combining rule-based detection with a calibrated TF-IDF/logistic-regression classifier. We extend the analysis of a previously reported experimental evaluation comprising 546 training prompts, 116 calibration prompts, and 7,064 external observations across four benchmarks, without introducing new model inference or experimental runs. Despite achieving an AUROC of 0.9515 on validation data, the detector exhibited substantial degradation under distribution shift, reaching an external macro AUROC of 0.5500. At the selected operating threshold, AETHON achieved a dataset-macro true-positive rate of 0.8098, accompanied by a false-positive rate of 0.6924. Moreover, 69.9% of benign NotInject prompts were incorrectly rejected, while the heuristic layer provided no additional detections beyond the supervised classifier. By distinguishing dataset-macro from pooled evaluation, examining the contribution of individual detection layers, and characterizing threshold-transfer failures, this study exposes critical limitations of conventional guardrail evaluation. The findings establish practical requirements for calibration governance, false-positive control, and reproducible security assessment, positioning AETHON as an efficient and auditable experimental framework while demonstrating why deployment readiness cannot be inferred from computational efficiency or in-domain detection performance alone.
