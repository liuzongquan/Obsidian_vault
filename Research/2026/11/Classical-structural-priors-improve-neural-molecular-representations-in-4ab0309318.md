---
title: "Classical structural priors improve neural molecular representations in molecule language models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21276"
tags: ["SAGA", "分子语言模型", "CKA"]
---

# Classical structural priors improve neural molecular representations in molecule language models

提出SAGA正则项用CKA把分子表示对齐到指纹相似度，提升检索与性质预测且不增加推理开销。

[阅读原文](https://arxiv.org/abs/2611.21276)

## 内容

arXiv:2611.21276v1 Announce Type: cross
Abstract: Classical molecular similarity is central to chemical information systems, yet molecule-language models trained on paired structure-text data do not necessarily organize molecular embeddings according to graded structural relationships. Here we introduce Structure-Aware Guided Alignment (SAGA), a training-only regularizer that uses Centered Kernel Alignment to align neural molecular representations with fingerprint-based Tanimoto similarity, without adding parameters or requiring fingerprints at inference. In MolCA and Atomas, SAGA improves molecule-text retrieval, shifts non-exact retrieval toward closer structural analogues, and increases average scaffold-split property-prediction performance, while molecular description and text-to-molecule generation are improved or preserved in single-run ablations. These results show that established chemoinformatics priors can make molecule-language representations more chemically faithful while retaining their multimodal utility.
