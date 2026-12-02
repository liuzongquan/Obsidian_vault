---
title: "Boundary Accuracy Does Not Predict Grading Correctness: A Controlled Error-Injection Study, Metric Audit and Pre-Registered Verdict on Meibomian Gland Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01345"
tags: ["睑板腺分割", "指标审计", "Dice"]
---

# Boundary Accuracy Does Not Predict Grading Correctness: A Controlled Error-Injection Study, Metric Audit and Pre-Registered Verdict on Meibomian Gland Segmentation

通过误差注入实验与40次配对训练审计睑板腺分割指标，发现边界误差极少改变分级，Dice对决策正确性相关性最弱。

[阅读原文](https://arxiv.org/abs/2612.01345)

## 内容

arXiv:2612.01345v1 Announce Type: new
Abstract: Background. Meibomian gland dysfunction (MGD) is graded by the proportion of gland dropout on infrared meibography, yet deep segmentation models are reported almost exclusively with Dice/IoU. The field has never systematically asked whether a better segmentation metric actually changes the clinical grade. Methods. We train four architectures (our stride-4 high-resolution fusion decoder MGD-Former plus UNet, AttentionUNet, SegResNet) under a patient-level 5-fold, 2-seed protocol on MGD-1K (999 images, 338 patients), giving 40 paired runs, then run four analyses needing no new data: an in-sample oracle bound for the single-scalar channel; 17 controlled perturbations on 999 ground-truth masks (33,277 trials) measuring the grade-flip rate of each error class; cross-run rank correlation between seven metrics and decision correctness; and a pre-registered test of a decision-aware loss (three arms, 30 runs). Results. (1) The single-scalar channel has a hard ceiling: even with perfect masks and cut-points fitted on the same data, QWK reaches only 0.490 (image) / 0.536 (patient). (2) Boundary errors are almost never lethal: breaking one gland through its middle flips 1.9% of cases versus 85.9% for deleting one, while real model error equals only 0.42 px of uniform boundary displacement. (3) Dice is the weakest model-selection metric (Spearman 0.56 against decision QWK, behind dropout-ratio error, ASSD and clDice). (4) The decision-aware loss misses its pre-registered threshold (+0.012 QWK, CI crossing zero). Conclusions. Four independent lines of evidence converge: the bottleneck lies not in pixel accuracy, reference-standard noise or training technique, but in compressing multiple morphological observations into one scalar and thresholding it. We recommend selecting models by dropout-ratio error or clDice, always reporting the flip rate, and building review triggers on other signals.
