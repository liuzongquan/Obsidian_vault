---
title: "Small Edits, Shifting Decisions: Benchmarking LLM Accuracy and Reliability on French Input Variants"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33493"
tags: ["法语变体", "校准可靠性"]
---

# Small Edits, Shifting Decisions: Benchmarking LLM Accuracy and Reliability on French Input Variants

论文构建法语表层变体基准，含4200组三元组12600条输入，评测两族六个模型，发现扰动强度上升时准确率下降、Brier与NLL上升，键盘错字影响最大。

[阅读原文](https://arxiv.org/abs/2610.33493)

## 内容

arXiv:2610.33493v1 Announce Type: new
Abstract: French users may omit apostrophes and diacritics or make keyboard typos in everyday input. The effects of these common variations on language model performance and prediction reliability remain insufficiently understood. To address this gap, we construct a controlled French surface-variant benchmark covering seven task types, with 4,200 original-low-high triplets (12,600 input instances). Each high-intensity variant retains all low-intensity edits and adds further changes. We evaluate six models from two LLM families. The results show that accuracy decreases and Brier score and negative log-likelihood (NLL) increase with perturbation intensity. Larger models show smaller accuracy losses under high intensity, but increases in Brier score and NLL do not consistently decrease with scale. Keyboard typos cause the largest losses in accuracy and the quality of predicted probabilities at the predefined high-intensity settings. Finally, calibration temperatures fitted on original inputs transfer effectively to surface variants. Combining calibration with input restoration further improves Brier score and NLL over either method alone while preserving restored accuracy. Our benchmark provides a unified framework for jointly evaluating task accuracy and prediction reliability under common French surface variations.
