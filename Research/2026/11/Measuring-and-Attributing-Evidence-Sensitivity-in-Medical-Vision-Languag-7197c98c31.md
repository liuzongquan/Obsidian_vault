---
title: "Measuring and Attributing Evidence Sensitivity in Medical Vision-Language Models via Symmetric Counterfactual Controls"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.13006"
tags: ["MedScope-4B", "反事实证据", "医学VLM"]
---

# Measuring and Attributing Evidence Sensitivity in Medical Vision-Language Models via Symmetric Counterfactual Controls

提出反事实证据框架量化医学VLM对图像的依赖，前沿模型仍虚报41.1%-61.6%被抹除病灶，MedScope-4B降至9.6%。

[阅读原文](https://arxiv.org/abs/2611.13006)

## 内容

arXiv:2611.13006v2 Announce Type: replace
Abstract: Medical vision-language models (VLMs) asked closed clinical questions ("Is there a polyp?") can score well by relying on the question rather than the image, and current hallucination benchmarks cannot separate true visual discrimination from editing shortcuts or shifts in the answer threshold. We introduce a Counterfactual Evidence Framework that pairs each lesion erasure with a shape- and tool-matched control edit elsewhere in the image, adds same-site ring controls, restored and partial erasures, degraded views and natural negatives, tests on held-out inpainting tools, separates discrimination (the Evidence Sensitivity Gap, ESG, and AUROC) from the answer threshold, and checks the labels with blinded physician readers and hidden-state probes. Across 507 main-test cases (1,115 views), nine frontier VLMs claim 41.1% to 61.6% of erased lesions (ESG 0.269 to 0.470), whereas MedScope-4B, a Qwen3.5-4B agent trained on automatically built counterfactual trajectories, claims 9.6% (ESG 0.758; p <= 0.001 in all 27 primary comparisons). Physician readers support automated erasure in colonoscopy, where frontier models still claim 45% of erased lesions against 1% for MedScope-4B, but call a finding present on 54.7% of pooled erased reads across all sources, which bounds what unverified erasure can certify. Across 12 pre-registered training or system arms and 270 decision policies screened under a rule fixed in advance, every apparent utility gain comes from shifting the threshold rather than improving held-out discrimination, and probes point to perception as the remaining limit. We also report a 0/48 pneumothorax failure on an external cohort; retraining with pneumothorax patients in every stage finds 53% of pneumothoraxes on new patients without changing the main-test results.
