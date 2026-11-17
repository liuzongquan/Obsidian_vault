---
title: "Interpretability-Guided Auditing for Clinical Language Models for Discharge Prediction"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18626"
tags: ["AuditBERT", "出院预测", "SHAP"]
---

# Interpretability-Guided Auditing for Clinical Language Models for Discharge Prediction

论文提出AuditBERT-Discharge，用SHAP识别并遮蔽出院相关词，降低临床出院预测模型对捷径线索的依赖。

[阅读原文](https://arxiv.org/abs/2611.18626)

## 内容

arXiv:2611.18626v1 Announce Type: new
Abstract: Clinical natural language processing (NLP) models for hospital discharge prediction are vulnerable to explicit discharge-related lexical cues in clinical notes, even when note timestamps are temporally filtered. These cues may act as proxies for future outcomes, leading models to rely on shortcut-like signals rather than clinically meaningful evidence. We propose AuditBERT-Discharge, a lightweight framework that reframes interpretability as a training-time auditing mechanism. Token-level SHAP attributions from an initial BioClinicalBERT model are used to identify highly attributed discharge-related tokens, which are subsequently masked in the training corpus before model retraining. We evaluate the framework on a retrospective cohort of elective spine surgery encounters from a single academic medical center. Qualitative attribution analysis and preliminary evaluation suggest that SHAP-guided auditing reduces reliance on explicit discharge-proxy language and yields more conservative, better-calibrated predictions, although improvements in discrimination are not uniform. These findings demonstrate the potential of interpretability-guided auditing as a practical strategy for identifying and constraining shortcut-like lexical dependencies in temporally sensitive clinical NLP tasks.
