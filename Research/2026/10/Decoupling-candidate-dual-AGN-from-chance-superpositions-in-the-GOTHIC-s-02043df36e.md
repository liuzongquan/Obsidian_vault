---
title: "Decoupling candidate dual AGN from chance superpositions in the GOTHIC survey via a deep-learning framework"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.24164"
tags: ["双活动星系核", "YOLOv11", "天文检测"]
---

# Decoupling candidate dual AGN from chance superpositions in the GOTHIC survey via a deep-learning framework

用YOLOv11定向框模型在SDSS图像中区分真实双活动星系核与前景星误配，验证精确率0.919并筛出2.96万候选。

[阅读原文](https://arxiv.org/abs/2608.24164)

## 内容

arXiv:2608.24164v2 Announce Type: replace-cross
Abstract: Dual active galactic nuclei (DAGN) mark a critical phase in the evolution of merging galaxies and the pairing of supermassive black holes, yet they remain difficult to identify in large imaging surveys because of projection effects and limited spatial resolution. Compact foreground stars and unresolved substructure can mimic dual nuclei through chance superposition, complicating automated detection. We revisit the 46,061 galaxies flagged but rejected as DAGN candidates by the GOTHIC pipeline, primarily because the two nuclei fell within the SDSS fibre aperture or exceeded its separation threshold. We train a supervised deep-learning framework based on the YOLOv11 oriented-bounding-box architecture on annotated SDSS imaging to separate genuine dual nuclei from foreground stellar contaminants and other spurious alignments. The final model attains a validation precision of 0.919, recall of 0.905, and $F\_1$ of 0.912, and yields 29,605 dual-nucleus candidates after removing star-dominated and blended detections. Structured visual inspection indicates that $54.5$--$62\%$ are consistent with genuine dual nuclei, implying $\sim(1.4$--$1.8)\times10^{4}$ plausible systems. Cross-calibrating the YOLO separation against the deterministic GOTHIC centroid measurement and restricting to the compact regime ($d \le 6.87''$) gives a conservative subset of $\sim 13{,}672$ candidates, reaching calibrated separations of $\sim 0.56''$. Spectroscopy of the most compact ($\le 1$~kpc) systems shows spectra dominated by stellar absorption, with no resolved double-peaked emission, so confirmation requires higher-resolution follow-up. The catalogue is a statistically refined list of candidates, not confirmed DAGN. Nonetheless, deep-learning detection substantially reduces contamination and expands the plausible DAGN census.
