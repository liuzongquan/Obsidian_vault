---
title: "Latent-Predisposition Personas for Heterogeneous and Reliable LLM Survey Simulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29805"
tags: ["LPP", "人格模拟", "问卷仿真"]
---

# Latent-Predisposition Personas for Heterogeneous and Reliable LLM Survey Simulation

提出潜在倾向人格LPP，降低LLM问卷模拟中过强的意见相关性并保持重测信度。

[阅读原文](https://arxiv.org/abs/2611.29805)

## 内容

arXiv:2611.29805v2 Announce Type: replace
Abstract: Simulated publics from LLM personas should match more than marginal distributions; they also need within-respondent coherence and stability. Drawing on research into mass belief systems, we show that standard persona prompting produces overly constrained publics. Across three model families and three U.S. surveys, opinions on unrelated issues are 1.6-4.6 times as correlated as in human samples, and party identification explains 2.5-7.6 times as much response variance. Common remedies (temperature, diversity instructions, backstories) weaken these correlations mainly by adding response noise. On Qwen, their ten-day test-retest reliability drops to 33-59% of the human level, and forcing consistent answers undoes their correlation gains. We propose Latent-Predisposition Personas (LPP), which introduces stable individual differences rather than noise. Each persona receives political engagement, value priorities, and party-relative issue deviations that occur more often as engagement falls. Response distributions are sharpened for consistency and calibrated to toplines and party crosstabs. At selected operating points, LPP is never significantly worse than any baseline, and is far more reliable than any baseline that matches its correlation error. At matched reliability (human-level or lower), it achieves the lowest correlation error across all six open-model settings. Even so, errors still exceed those between human samples, and gains on framing effects and a frontier closed model remain partial.
