---
title: "Patient-Specific Residual-Error Modeling in Personalized Mandarin Dysarthric ASR: Distributional Fidelity and Correction Diagnostics"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37554"
tags: ["构音障碍ASR", "残差误差", "个性化"]
---

# Patient-Specific Residual-Error Modeling in Personalized Mandarin Dysarthric ASR: Distributional Fidelity and Correction Diagnostics

从对齐中估计患者特定残差错误分布并生成合成文本，发现其分布保真更高但纠错净收益被有害改动抵消。

[阅读原文](https://arxiv.org/abs/2611.37554)

## 内容

arXiv:2611.37554v1 Announce Type: new
Abstract: Personalized ASR can reduce errors in dysarthric speech, yet the substitutions, deletions, and insertions that remain after adaptation may still vary across patients. Recent studies have used synthetic data for ASR personalization, but mainly ask whether it improves recognition; whether it reproduces a target patient's post-adaptation error distribution remains unclear. We estimate patient-specific residual-error distributions from reference-hypothesis alignments and use them to generate corrupted text. With clean text, edit counts and locations, randomization, and generation budgets matched, we compare patient-specific and target-excluded population models using residual-error distribution fidelity (the agreement between generated and observed error distributions). Patient-specific generation better matched observed errors for seven of eight patients, showing that post-adaptation errors retain patient-specific structure useful for synthetic error design. In a matched correction diagnostic, training on patient-specific errors produced nearly five times as many exact repairs as training on population errors, but its higher edit rate introduced enough harmful changes to erase the net gain. These results support patient-specific residual-error modeling for synthetic text design while separating distributional fidelity from correction utility: net gains also require better correction candidates and selective edit acceptance.
