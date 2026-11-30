---
title: "Closing the Perception-Report Gap in Chest CT Reporting through Autoregressive Finding Decisions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36668"
tags: ["胸部CT报告", "决策优先生成", "CT-RATE"]
---

# Closing the Perception-Report Gap in Chest CT Reporting through Autoregressive Finding Decisions

提出决策优先生成，让视频语言模型先逐项判断异常再写报告，在CT-RATE上达到单模型最佳宏F1。

[阅读原文](https://arxiv.org/abs/2611.36668)

## 内容

arXiv:2611.36668v1 Announce Type: new
Abstract: Chest CT report generators can omit abnormalities that remain recoverable from their visual representations. We close this perception-report gap by training the report decoder to make explicit finding decisions before composing the report. In decision-first generation, a video language model answers yes or no for each finding, then continues into a descriptive state and the report, conditioned on its own answers. Finding-specific positive-answer weighting aligns these decisions with the objective of recovering abnormalities. Trained by supervised fine-tuning with CT-RATE as its sole task-specific CT corpus, the full-scale generator achieves 0.628 report-label macro-F1, establishing state-of-the-art single-model performance on the corrected CT-RATE protocol without additional preference or reinforcement learning. Matched component controls identify the coupling of explicit decisions and positive-answer weighting as the source of the gain. The full-scale model recovers findings in its reports at the level of a supervised visual readout used for analysis. Editing individual decisions redirects the corresponding report content. Complementary interventions on finding presence and reference templates distinguish gains in finding recovery from gains in reference-template agreement. Together, these results identify the decoder's content decisions as a practical target for learning stronger CT report generators. Code and model weights will be released.
