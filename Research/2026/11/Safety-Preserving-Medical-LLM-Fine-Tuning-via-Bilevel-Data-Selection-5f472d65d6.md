---
title: "Safety-Preserving Medical LLM Fine-Tuning via Bilevel Data Selection"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20643"
tags: ["S-BDS", "医疗SFT", "安全微调"]
---

# Safety-Preserving Medical LLM Fine-Tuning via Bilevel Data Selection

论文提出S-BDS双层数据选择，在HealthBench与PatientSafetyBench上安全率超强基线4.64和3.00个百分点。

[阅读原文](https://arxiv.org/abs/2611.20643)

## 内容

arXiv:2611.20643v1 Announce Type: new
Abstract: As general large language models (LLMs) are increasingly adapted for patient-facing medical applications, improving medical capability while controlling patient-facing risks remains a critical challenge. Large-scale medical instruction data are essential for acquiring domain knowledge through supervised fine-tuning (SFT), but unsafe responses can undermine existing safety alignment. To address this problem, we propose Scalable Bilevel Data Selection (S-BDS) for safety-preserving medical SFT. By controlling selection-weight concentration, S-BDS enables reliable sample ranking over large candidate pools and identifies training examples that improve medical capability while controlling patient-facing risks. We combine clinician-validated safe data and selected data with unscreened medical instruction data for SFT, and jointly evaluate medical capability and patient-facing safety on HealthBench and PatientSafetyBench, respectively. Experiments across Llama and Qwen models show that S-BDS achieves the highest safe rates among all compared methods, outperforming the strongest baselines by 4.64 and 3.00 percentage points, respectively, while maintaining competitive medical capability. Further experiments show that varying the safety-oriented weight during SFT controls the trade-off between medical capability and patient-facing safety.
