---
title: "Beyond AUROC: Deployment-Aware Evaluation of Model-Internal Jailbreak Detectors"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11067"
tags: ["越狱检测", "误报率", "校准数据"]
---

# Beyond AUROC: Deployment-Aware Evaluation of Model-Internal Jailbreak Detectors

论文从部署视角审计四类模型内部越狱检测器，发现按策划良性提示校准的阈值在真实流量上常失守误报预算，且家族级覆盖存在缺口。

[阅读原文](https://arxiv.org/abs/2611.11067)

## 内容

arXiv:2611.11067v1 Announce Type: cross
Abstract: Large language models (LLMs) are increasingly deployed in user-facing systems, where jailbreak attacks can bypass safety controls and induce harmful and policy-violating outputs. Recent model-internal detectors use hidden representations, gradients, or internal signals to identify such prompts, but their practical security value depends critically on behavior at low false-positive operating points rather than on area under the receiver operating characteristic curve (AUROC) alone.
We study two data dependencies that shape this behavior: calibration data, which determine the detection threshold, and reference data, which can influence detector scores. Across four model-internal detectors, four LLMs, and twelve jailbreak families, thresholds calibrated on curated benign prompts frequently fail to preserve their false-positive rate (FPR) budgets on real-user traffic. Recalibration improves false-positive control but reveals substantial family-level coverage gaps, including cases with high AUROC but low true-positive rate (TPR). Causal reference-set interventions show that changing reference composition can substantially alter family-level detection and that improving coverage of one attack family can reduce coverage of others.
These findings show that calibration and reference data are part of a detector's security behavior. We therefore recommend evaluating model-internal jailbreak defenses using realized FPR on deployment-like traffic and per-family TPR at explicit low-FPR operating points, with AUROC used as a complementary ranking metric rather than the primary security measure.
