---
title: "Trustworthy AI for Aviation Safety: Ontology-Defined Graph Learning, Cross-Dataset Reliability, and Confidence-Based Human Oversight"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00376"
tags: ["航空安全", "本体图学习", "选择性预测"]
---

# Trustworthy AI for Aviation Safety: Ontology-Defined Graph Learning, Cross-Dataset Reliability, and Confidence-Based Human Oversight

构建基于NTSB与ATSB 650份事故叙述的可信AI框架，R-GCN外部Micro-F1为0.8596，并用置信度接受-核验-弃权策略支持人工监督。

[阅读原文](https://arxiv.org/abs/2612.00376)

## 内容

arXiv:2612.00376v1 Announce Type: new
Abstract: Reliable artificial intelligence (AI) for safety-critical engineering requires accurate predictions and uncertainty-aware decision mechanisms that support human oversight. This study presents a trustworthy AI framework for aviation safety analysis integrating ontology-defined semantic prediction, graph learning, probability calibration, and selective decision-making. A benchmark of 650 aviation occurrence narratives from the National Transportation Safety Board (NTSB) and Australian Transport Safety Bureau (ATSB) was constructed using a narrative-only annotation protocol covering 16 concept and relation categories. Frozen RoBERTa representations and narrative-derived linguistic graphs were used to compare five predictive architectures. Evaluation incorporated a locked subset of 100 AI-assisted, researcher-batch-approved narratives. On the NTSB test subset, GCN, R-GCN, and self-only HGT achieved Micro-F1 scores of 0.8850, 0.8844, and 0.8858, respectively. R-GCN achieved the highest external Micro-F1 of 0.8596, while structural ablation revealed no aggregate advantage from full heterogeneous message passing. Validation-derived temperature scaling reduced the external R-GCN Brier score from 0.1325 to 0.1265. A confidence-based accept-verify-abstain policy separated narratives into groups with progressively higher prediction error, with external abstention rates ranging from 42% to 48%. These findings challenge the assumption that architectural complexity necessarily improves predictive reliability and demonstrate the potential of selective prediction to prioritise human oversight under cross-dataset distribution differences. The framework provides a foundation for reliability-aware engineering decision support with explicitly bounded automated decision-making.
