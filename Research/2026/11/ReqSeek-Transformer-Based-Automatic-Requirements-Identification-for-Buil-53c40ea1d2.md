---
title: "ReqSeek: Transformer-Based Automatic Requirements Identification for Building Large Requirements Datasets"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 70
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29722"
tags: ["ReqSeek", "需求识别", "RoBERTa"]
---

# ReqSeek: Transformer-Based Automatic Requirements Identification for Building Large Requirements Datasets

提出基于RoBERTa的需求自动识别模型ReqSeek，在2,396条样本上F1约0.89，并据此构建含10,201条需求的SwaRD数据集。

[阅读原文](https://arxiv.org/abs/2611.29722)

## 内容

arXiv:2611.29722v1 Announce Type: cross
Abstract: Large, diverse, and high-quality datasets are significant for advancing AI in requirements engineering, yet automated identification of requirements from Software Requirement Specifications (SRS) remains a challenge. Automatic Requirements Identification (ARI) methods demonstrate limited generalization to unseen documents across heterogeneous SRSs. This work presents ReqSeek, a transformer-based, domain-agnostic ARI model for recognizing ISO 29148-style requirements in SRS documents, supporting dataset construction. We curated the Automatic Requirements Identification Dataset (ARID), comprising 2,396 training instances from 23 heterogeneous SRSs, and fine-tuned four transformer architectures. RoBERTa was selected as the base model for ReqSeek and achieved 95% precision, recall, F1, and F0.89 on the held-out evaluation set. Exploratory human-model benchmarking showed performance comparable to humans while requiring substantially less prediction time than manual annotation. Post-hoc evaluation on out-of-domain (OoD) SRSs provided evidence of requirement identification beyond ARID. Robustness analysis demonstrated ReqSeek's insensitivity to minor linguistic variations while maintaining sensitivity to major ISO 29148-style violations. We applied ReqSeek to construct the Software Requirements Dataset (SwaRD), identifying 10,201 ISO 29148-style requirements from 231 industrial SRSs. SwaRD aligns with textual and semantic properties of human-curated datasets while exceeding them in scale and domain diversity. Our results suggest that transformer-based ARI can provide precise and generalizable requirements identification.
