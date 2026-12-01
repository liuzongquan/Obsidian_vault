---
title: "Eye-Specific Supervision and Fellow-Eye Leakage Audit for Multi-Disease Binocular Fundus Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39106"
tags: ["眼底图像", "眼别监督", "标签审计"]
---

# Eye-Specific Supervision and Fellow-Eye Leakage Audit for Multi-Disease Binocular Fundus Recognition

审计ODIR-5K标签与划分问题，解析出735个缺失眼别标签，严格患者划分下ConvNeXt-Tiny宏AUC从0.884升至0.911。

[阅读原文](https://arxiv.org/abs/2611.39106)

## 内容

arXiv:2611.39106v1 Announce Type: new
Abstract: Multi-disease retinal classifiers are only as reliable as their training labels and evaluation splits, yet common practices on ODIR-5K compromise both. Although ODIR-5K pairs left and right fundus photographs with eye-specific clinician keywords, binary targets exist only at the patient level, and a popular flattened CSV drops fellow eyes while keeping just one diagnosis per eye. Most published works therefore copy patient diagnoses onto both eyes, even though nearly half of diseased patients have unilateral findings, or split the CSV randomly by image row so fellow eyes appear in both training and test sets. We audited both shortcuts and built a keyword parser that recovers 735 missing eye-level labels from the clinical text. Under a strict patient-level split across ConvNeXt-Tiny and ResNet-50d, eye-specific labels raised ConvNeXt-Tiny macro area under the receiver operating characteristic curve (AUC) from 0.884 to 0.911 over copied patient targets, increased hypertensive retinopathy AUC from 0.748 to 0.900, and improved zero-shot transfer to APTOS-2019. In a matched-cohort audit, random row splitting inflated macro-AUC by 1.2 percentage points from fellow-eye exposure alone. With clean eye-level supervision, parameter-free min/max pooling matched learned binocular fusion heads, and combining binary cross-entropy with Asymmetric Loss reached 0.920 macro-AUC. Post-hoc Platt scaling reduced Asymmetric Loss expected calibration error from 0.275 to 0.029. On ODIR-5K, clean eye labels, patient-level splits, and calibration matter more than complex fusion layers.
