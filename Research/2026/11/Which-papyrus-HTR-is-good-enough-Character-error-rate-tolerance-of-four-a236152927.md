---
title: "Which papyrus HTR is good enough? Character-error-rate tolerance of four papyrological tasks on Greek texts"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 73
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.37755"
tags: ["纸草学", "HTR", "字符错误率"]
---

# Which papyrus HTR is good enough? Character-error-rate tolerance of four papyrological tasks on Greek texts

测量四项纸草学任务可容忍的字符错误率，文献类型分类在20% CER内保持90%指标。

[阅读原文](https://arxiv.org/abs/2609.37755)

## 内容

arXiv:2609.37755v2 Announce Type: replace
Abstract: Purpose: Most Greek papyri are unpublished, and handwritten text recognition (HTR) could open them to scholars. How accurate it must be for a given papyrological task is unknown. We measure the character error rate (CER) that four such tasks tolerate, with published editions as ground truth. Methods: From the 63,846 Greek texts of papyri.info we derive an error-free, letters-only transcription and degrade it to exact CERs of 1-50%. We test small models for document type, dating and documentary-versus-literary classification, trained on clean text, and eight search methods (three filters and five ranking methods). We validate the noise on real HTR output: 373 papyri unseen by the Anagnostes recogniser (889 images, 7,584 lines) are compared with synthetic twins degraded to the same CER. Results: The models keep, on average, 90% of their metric up to 20% CER for documentary-versus-literary classification, 7.5% for document type, 5% for subtypes and search, and 3% for dating. On real output (median CER 22%) the tasks lose less than on the twins: document-type classification keeps a macro-F1 of 0.82 against 0.50, and the same is seen in dating. We believe this is because real errors come in runs and leave more text intact; the thresholds are lower bounds. Conclusion: The study gives a CER target for each task, releases corpora and code, and shows that imperfect recognition is already useful for some tasks.
