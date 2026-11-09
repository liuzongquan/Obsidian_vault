---
title: "Causal Representation Learning from Multimodal Clinical Records under Non-Random Modality Missingness"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2509.17228"
tags: ["因果表示学习", "模态缺失", "MIMIC-IV"]
---

# Causal Representation Learning from Multimodal Clinical Records under Non-Random Modality Missingness

针对临床多模态记录的非随机模态缺失，提出融合缺失模式的因果表示学习框架，再入院AUC最高提升4.3%。

[阅读原文](https://arxiv.org/abs/2509.17228)

## 内容

arXiv:2509.17228v2 Announce Type: replace-cross
Abstract: Clinical notes contain rich patient information, such as diagnoses or medications, making them valuable for patient representation learning. Recent advances in large language models have further improved the ability to extract meaningful representations from clinical texts. However, clinical notes are often missing. For example, in our MIMIC-IV cohort, 35.15% of patients have no eligible discharge summaries. In such cases, representations can be learned from other modalities such as structured data, chest X-rays, or radiology reports. Yet the availability of these modalities is influenced by clinical decision-making and varies across patients, potentially producing modality missing-not-at-random (MMNAR) patterns. We propose a causal representation learning framework that leverages observed data and informative missingness in multimodal clinical records. It consists of: (1) an MMNAR-aware modality fusion component that integrates structured data, imaging, and text while conditioning on missingness patterns to capture patient health and clinician-driven assignment; (2) a modality reconstruction component with latent alignment to preserve modality information in the learned representation; and (3) a multitask outcome prediction model with a rectifier that corrects for residual bias from specific modality observation patterns. Comprehensive evaluations across MIMIC-IV and eICU show consistent gains over the strongest baselines, achieving relative AUC improvements of up to 4.3% for hospital readmission and 2.7% for ICU admission.
