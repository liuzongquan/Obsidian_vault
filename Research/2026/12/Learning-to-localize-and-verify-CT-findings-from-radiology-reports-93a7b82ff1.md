---
title: "Learning to localize and verify CT findings from radiology reports"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00408"
tags: ["3D-DiFocuser", "CT定位", "可解释性"]
---

# Learning to localize and verify CT findings from radiology reports

提出3D-DiFocuser，从报告学习定位CT病灶，注意力图在55.8%案例中有助定位。

[阅读原文](https://arxiv.org/abs/2612.00408)

## 内容

arXiv:2612.00408v1 Announce Type: cross
Abstract: Before radiologists can trust an AI reading of a chest CT, they need to see where the model finds each abnormality and whether its probabilities can be taken at face value. Current CT vision-language models pool the volume before reading the report, diluting small findings, and offer no evidence of their own. In 3D-DiFocuser, trained from radiology reports alone, each finding reads the complete 3D scan, and the decoder's attention is its evidence map. In a double-blind study, four radiologists and a trained clinician found the map helpful for locating the finding in 55.8% of cases (95% CI 49.3-61.9), against 5.2% (3.2-7.4) for public models. In an independent cohort of 503 pre-operative CTs from a hospital unseen in training, the map peak fell in the tumour box for 66.77% of the 331 evaluable patients (95% CI 61.33-71.60), against 28.40% (23.26-33.23) for the best public model. Without recalibration, its probabilities were the best calibrated on three chest datasets.
