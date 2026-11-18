---
title: "When Lower Harm Misleads: Auditing Concept Corrections"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22084"
tags: ["概念修正", "BI-RADS", "审计协议"]
---

# When Lower Harm Misleads: Auditing Concept Corrections

论文提出修正审计协议，指出损害降低可能掩盖修正响应变弱，需结合有用增益与起点评估。

[阅读原文](https://arxiv.org/abs/2611.22084)

## 内容

arXiv:2611.22084v1 Announce Type: new
Abstract: An expert who corrects a concept prediction, such as a BI-RADS descriptor in breast ultrasound, expects the diagnosis to improve. Objectives that reduce the harm of such corrections are judged by harm and accuracy, yet harm also falls when a model responds less to every correction or starts from a worse uncorrected prediction, the reference for harm. We propose a correction audit, a reproducible evaluation protocol that separates these explanations: it splits each correction into harm and useful gain on identical events, separates the starting prediction from the correction response, and compares objectives with amplitude baselines matched in source harm. On three breast-ultrasound sources, worst-case correction training, evaluated from the mean-case model's start, lowers harm but gives up more useful gain in all 21 source comparisons pooled over six seeds, raising the corrected negative log-likelihood (NLL); from the same start, selecting between the objectives by harm picks the less helpful model on all three sources. On CUB, a monotonic harm penalty at its reported weight lowers path-level harm in all 80 concept sets while raising the NLL in all 80, almost entirely before any correction. At a fixed start, rescaling both responses to the same source harm reproduces the penalty's mean harm, useful gain and NLL on single-concept corrections within a prespecified margin of 0.0005 nat, although the two responses point in different directions. Lower harm therefore signals better corrections only when it is read together with useful gain, absolute risk and the start it is measured from.
