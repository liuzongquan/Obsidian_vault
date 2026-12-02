---
title: "Confident, Not Calibrated: Auditing System-One Decision Models and LLMs for Automated Triage"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00235"
tags: ["置信度校准", "Laya", "自动化分诊"]
---

# Confident, Not Calibrated: Auditing System-One Decision Models and LLMs for Automated Triage

审计Laya决策模型与Qwen3-8B置信度，发现Laya自信但未校准，选项顺序与语言显著影响表现。

[阅读原文](https://arxiv.org/abs/2612.00235)

## 内容

arXiv:2612.00235v1 Announce Type: cross
Abstract: Decision models that return a probability for every option in a single forward pass are being built to automate choices such as routing a support ticket, acting only when they are confident. That only works if their probabilities are calibrated, meaning that 90% confidence is right about 9 times in 10. We present an independent audit of this confidence for Laya, an open System-One decision model, on CLINC150, Banking77 and MASSIVE (11 languages, 35 configurations), and compare it on the same items with an open LLM, Qwen3-8B. Laya is confident but not calibrated, and in no consistent direction: its probabilities are too low on one benchmark and too high on the others, and its own shipped temperatures make them worse in both directions. Its answers change with the order of the options (only 28% of items keep their answer across 11 orderings), its accuracy falls from 79% to 46% between 20 and 40 options, and it fails silently in low-resource languages (17% accuracy at 69% confidence on Khmer). Qwen3-8B is 6 to 34 points more accurate and consistently over-confident, but its stated confidence ranks answers worse than Laya's on four of five datasets, and the best-calibrated signal, agreement between repeated answers, cannot certify any automation. A cascade from Laya to the LLM saves 11 to 49% of LLM compute at equal or better accuracy, but only where Laya is itself competent. We recommend recalibrating per deployment, gating automation on risk-controlled thresholds, and judging confidence by ranking and certified coverage rather than calibration error alone. Code: https://doi.org/10.5281/zenodo.24692723
