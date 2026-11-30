---
title: "Longitudinal Report Generation for Multimodal Brain MRI: A Change-Focused Metric and Vision-Language System"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.00593"
tags: ["脑MRI报告", "Rad-Δ指标", "BrainDiff"]
---

# Longitudinal Report Generation for Multimodal Brain MRI: A Change-Focused Metric and Vision-Language System

提出变化聚焦指标Rad-Δ与首个脑MRI纵向视觉语言系统BrainDiff，提升区间变化报告一致性。

[阅读原文](https://arxiv.org/abs/2609.00593)

## 内容

arXiv:2609.00593v3 Announce Type: replace
Abstract: Neuroradiologists rarely read a scan in isolation, since the clinical question is often what has changed. Yet existing evaluation metrics can conflate change detection with repetition of prior findings. On brain MRI, entity-overlap metrics such as RadGraph-XL F1 favor reports with incorrect interval changes over faithful paraphrases in more than 99% of comparisons. We address this gap through change-focused evaluation and training for longitudinal reporting. We first introduce Rad-$\Delta$, a metric for interval change agreement. It is the only metric above chance in every test, reaching AUCs of 0.85 to 0.87 on scripted change errors and LLM-reader judgments where existing metrics reach at most 0.73. Beyond brain MRI, Rad-$\Delta$ leads in three of four chest X-ray tests at substantially lower cost than LLM-based metrics, and its change labels agree with radiologist-verified labels on MS-CXR-T at $\kappa = 0.89$. We also present BrainDiff, to our knowledge the first longitudinal vision-language system for brain MRI, trained with a status-first report format and a change-pretraining curriculum. On matched patient pairs, BrainDiff achieves the highest Rad-$\Delta$ macro-MCC (0.266 internal, 0.196 external), reader scores on changed pairs, and F1$\_{temp}$ of all compared systems, retaining 98% of internal change agreement externally. It uses 431 visual tokens per scan pair and 0.09 s to first token, versus 3,448 and 0.43 s for fine-tuned Qwen3-VL-8B and at least 5,172 and 2.96 s for MedGemma-27B. Finally, in BrainDiff (brain MRI) and MAIRA-2 (chest X-ray), likelihood scoring distinguishes worsening from improvement earlier in training than generated reports do. Our training closes this gap earliest on brain MRI and improves reported change direction over standard training at every evaluated epoch in both models. Code is publicly available at https://github.com/jhuldr/BrainDiff.
