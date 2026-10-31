---
title: "QMUL_AK at AISA-ArabicFC: Schema-Constrained Function Calling with ALLaM"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37995"
tags: ["ALLaM-7B", "函数调用", "阿拉伯语"]
---

# QMUL_AK at AISA-ArabicFC: Schema-Constrained Function Calling with ALLaM

基于ALLaM-7B的阿拉伯语函数调用系统，盲测总分0.9253/0.9380，方言鲁棒性赛道第一。

[阅读原文](https://arxiv.org/abs/2610.37995)

## 内容

arXiv:2610.37995v1 Announce Type: new
Abstract: We describe the QMUL\_AK submission to AISA-ArabicFC 2026. The system adapts the Arabic-English ALLaM-7B-Instruct model to function calling with low-rank adaptation (LoRA). It combines an Arabic schema-aware prompt, dialect and no-call resampling, a token-weighted training objective, and deterministic validation of generated calls against the candidate tool schema. The same output supports Track A function calling and Track B reasoning-augmented calling. Training uses only the official task data. On the development set, the system achieves 0.9982 function accuracy and 0.8920 argument exact match, corresponding to overall A and B scores of 0.9345 and 0.9454. On the blind test set, the system reaches overall A and B scores of 0.9253 and 0.9380, ranking 3rd on both submission tracks and 1st of 21 teams on the Track C dialect-robustness diagnostic with a macro-averaged score of 0.9075 and the smallest dialect gap in the shared task (0.077). The results show that function selection is nearly saturated, while argument extraction remains the main source of error.
