---
title: "MedDM-Bench: Multimodal Evaluation of Decision Models in Medicine"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05872"
tags: ["MedDM-Bench", "临床决策", "多模态评测"]
---

# MedDM-Bench: Multimodal Evaluation of Decision Models in Medicine

发布MedDM-Bench链接胸片与病历评估单步医疗决策模型，揭示校准与视觉证据传播差异。

[阅读原文](https://arxiv.org/abs/2612.05872)

## 内容

arXiv:2612.05872v1 Announce Type: new
Abstract: Decision models map inputs and predefined options directly to probabilities in a single pass, offering sub-second responses for time-critical clinical care. Yet existing benchmarks largely evaluate disconnected tasks on isolated text or images, obscuring whether single-pass scoring sustains calibrated probabilities across linked encounters and how visual evidence propagates to risk estimates. We introduce MedDM-Bench, linking chest radiographs and clinical records within explicit time windows across 7,515 emergency and inpatient encounters (10,021 records) and 14 finding, risk, and visit-attribute tasks. Auditing three decision models against six general and medical generative vision-language models (VLMs) yields three key insights: (1) Deployed latency and raw scale vs. calibrated discrimination: under official APIs, the leading decision model delivers $10\times$ lower direct-query latency, highest AUROC point estimates on 6/8 radiographic findings, and lower raw Brier error on all 4/4 balanced risk cohorts, whereas the top generative VLM attains higher risk AUROC and lower Brier error after patient-grouped calibration (holding under 5% prior-odds sensitivity); (2) Reader vs. downstream dependence: modular text-mediated pipelines show that while direct image encoding leads on finding detection (7/8 point estimates), downstream model choice---largely constant scale offsets---dominates probability variance in clinical risk prediction; and (3) Fragility under missing visual content and report conflict: blank gray images trigger opposite certainty shifts between JEV-1.14 and GPT-6.1-sol, unmarked conflicting reports invert non-device finding AUROC below 0.50, and answer confidence filters review errors far more reliably than stated sufficiency.
