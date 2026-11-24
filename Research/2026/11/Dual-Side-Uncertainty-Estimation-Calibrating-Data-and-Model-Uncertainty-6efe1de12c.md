---
title: "Dual-Side Uncertainty Estimation: Calibrating Data and Model Uncertainty into a Shared Probability Space"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29284"
tags: ["DUE", "不确定性估计", "多模态意图"]
---

# Dual-Side Uncertainty Estimation: Calibrating Data and Model Uncertainty into a Shared Probability Space

提出双侧不确定性估计DUE，将输入与输出不确定性校准到统一概率空间估计生成风险。

[阅读原文](https://arxiv.org/abs/2611.29284)

## 内容

arXiv:2611.29284v1 Announce Type: new
Abstract: Multimodal user intention analysis infers latent goals from heterogeneous behavioral observations but faces cross-modal input mismatch and output semantic errors. Existing uncertainty estimators focus on input reliability or output confidence and often reduce token uncertainty to simple statistics, overlooking structured dependencies. We propose DUE (Dual-Side Uncertainty Estimation), which jointly estimates input-side aleatoric and sentence-level epistemic uncertainty. From a single generation, Dirichlet perturbations of cross-layer representations produce an ordered token uncertainty sequence. A sequence-aware Normal-Inverse-Gamma estimator uses this sequence to quantify epistemic uncertainty and confidence in its estimate. Evidential multimodal alignment captures aleatoric uncertainty from noisy, incomplete, or inconsistent inputs. DUE calibrates both heterogeneous scores into a shared error-probability space and sequentially fuses them to estimate overall generation risk. Experiments demonstrate strong performance in input-mismatch detection, output semantic-error detection, and overall reliability estimation without repeated generation.
