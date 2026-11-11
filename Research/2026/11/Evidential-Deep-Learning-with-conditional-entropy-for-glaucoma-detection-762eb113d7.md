---
title: "Evidential Deep Learning with conditional entropy for glaucoma detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 64
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.13513"
tags: ["证据深度学习", "青光眼", "条件熵"]
---

# Evidential Deep Learning with conditional entropy for glaucoma detection

提出以条件熵正则的证据深度学习做青光眼检测不确定性估计，校准误差低于深度集成等方法。

[阅读原文](https://arxiv.org/abs/2611.13513)

## 内容

arXiv:2611.13513v1 Announce Type: new
Abstract: We propose a novel conditional entropy function as a basis for quantifying predictive uncertainty in Evidential Deep Learning (EDL) for glaucoma detection from retinal fundus images. Using the EyePACS-AIROGS-light-V2 and RIM-ONE-DL datasets for validation, we found that our proposed EDL model regularized by conditional entropy function produced uncertainty estimates with substantially lower calibration errors than Deep Ensembles, MC Dropout, post-hoc calibration and the conventional EDL framework based on Dempster uncertainty. To further probe our models' interpretability, we analyzed Grad-CAM heatmaps using a focus index representing spatial concentration. Compared with the other uncertainty quantification methods, EDL models exhibited greater separation between the index distributions of correctly and incorrectly classified fundus images. In particular, false negatives were associated with localized Grad-CAM activations that were displaced from the optic disc, consistent with its established clinical importance in glaucoma assessment. Overall, our findings suggest that our proposed EDL framework for glaucoma detection provides not only enhanced uncertainty calibration but also admits a more physiologically consistent interpretability.
