---
title: "EmoTrack: Clinical-Semantic Modeling for Text-Based Depression Severity Estimation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.22286"
tags: ["EmoTrack", "抑郁评估", "PHQ-8"]
---

# EmoTrack: Clinical-Semantic Modeling for Text-Based Depression Severity Estimation

提出EmoTrack临床语义模型，从咨询文本估计PHQ-8抑郁严重度，DAIC-WOZ MAE降12.5%。

[阅读原文](https://arxiv.org/abs/2605.22286)

## 内容

arXiv:2605.22286v3 Announce Type: replace-cross
Abstract: Text-based counseling is widely adopted across online mental health platforms, where automatically estimating depressive symptom severity from transcripts is vital for client safety and clinical monitoring. We therefore study prediction of the standard eight-item Patient Health Questionnaire (PHQ-8) total score directly from counseling sessions. Existing clinical-based methods obtain structured assessments through large language model inference but summarize away individual client turns. Training-based methods preserve turn semantics but must learn clinical structure from limited labels. Integrating these representations requires preserving clinical-feature identity and selecting evidence relevant to each symptom. We propose EmoTrack, which jointly encodes clinical-feature tokens and frozen client-turn embeddings, then uses PHQ-8 item queries to estimate total severity. Optional gated memory incorporates evidence from the preceding session. To support controlled evaluation in the multi-session setting, we introduce CounselArc, a synthetic counseling dataset with session-level PHQ-8 supervision for predicting current-session severity with optional prior-session context. Across real DAIC-WOZ interviews, transfer to E-DAIC, and three longitudinal datasets, EmoTrack achieves the lowest normalized aggregate error. It reduces DAIC-WOZ mean absolute error by 12.5% and aggregate error by approximately 8.6%, each relative to the strongest baseline for that measure.
