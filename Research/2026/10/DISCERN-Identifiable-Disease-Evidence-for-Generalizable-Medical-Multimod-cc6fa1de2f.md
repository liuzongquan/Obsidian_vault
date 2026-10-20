---
title: "DISCERN: Identifiable Disease Evidence for Generalizable Medical Multimodal Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23952"
tags: ["DISCERN", "因果推断", "医学多模态"]
---

# DISCERN: Identifiable Disease Evidence for Generalizable Medical Multimodal Learning

DISCERN用潜在结构因果模型识别疾病证据，跨队列AUROC提升约0.035。

[阅读原文](https://arxiv.org/abs/2610.23952)

## 内容

arXiv:2610.23952v1 Announce Type: cross
Abstract: Clinical multimodal models can learn enrollment shortcuts shared across modalities and fail on new cohorts. We model these data through a latent structural causal model: disease state and background factors generate physiology through shared mechanisms, while cohorts differ in selection and measurement. Holding acquisition fixed, we identify conditional disease evidence without observing disease-state labels or recovering the full causal model. In common Gaussian coordinates, cross-cohort state alignment and natural-parameter changes identify a minimal selection statistic; conditioning on it removes enrollment-dependent evidence and yields an identifiable reference posterior within the specified shift family. State-dependent interactions can carry evidence invisible to individual-modality posteriors, motivating joint, information-preserving representations. DISCERN combines an information-lattice encoder, a latent-state model, and an outcome head through joint training. Under reversed synthetic enrollment on known latent coordinates, conditioning raises state AUROC from 0.043 to 0.883 and from 0.265 to 0.825, while random conditioning does not. Exploratory cross-database mortality experiments between eICU and MIMIC-IV improve AUROC over matched empirical risk minimization by 0.036 and 0.035. Learned-coordinate diagnostics distinguish preservation of state information from identification of the coordinates required by the estimator.
