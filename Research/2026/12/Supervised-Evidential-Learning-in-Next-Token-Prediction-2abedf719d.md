---
title: "Supervised Evidential Learning in Next-Token Prediction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.26268"
tags: ["ENTOP", "证据学习", "下一词预测"]
---

# Supervised Evidential Learning in Next-Token Prediction

提出带显式训练暴露证据目标的ENTOP，65参数读出器检测未见8-gram，AUROC达0.759。

[阅读原文](https://arxiv.org/abs/2609.26268)

## 内容

arXiv:2609.26268v2 Announce Type: replace
Abstract: Next-token prediction is central to large language and multimodal models, yet how to define and learn the evidence supporting a prediction remains an open challenge. Predictive confidence and evidence strength are distinct: the same probability may have vastly different supporting evidence. Separating the Dirichlet mean \(m\) from concentration \(S\) does not identify evidence. Theoretical analysis clarifies why exposure-independent prediction and evidential losses do not directly identify training exposure. We introduce Evidential Next-Token Prediction (ENTOP), a formulation with explicit, training-derived evidence targets. Across two novels and three context lengths, exposure supervision yields modest confidence-adjusted count associations on contexts withheld from evidence supervision, unlike implicit evidential learning. A 65-parameter readout detects unseen 8-grams (AUROC \(0.759\pm0.006\) versus \(0.493\pm0.003\) for predictive entropy). Controlled interventions support a form-based frequency-prior interpretation rather than exact exposure histories. A constant predictor better estimates concentration targets under natural type weighting, and exposure evidence does not improve error deferral. Contextual consistency, a preliminary step towards semantic evidence, provides a distinct target and small complementary gains over predictive entropy in error deferral, although direct reference scoring remains better. These findings distinguish evidence representation, identification, calibration and decision utility.
