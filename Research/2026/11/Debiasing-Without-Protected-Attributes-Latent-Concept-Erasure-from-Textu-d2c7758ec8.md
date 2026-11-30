---
title: "Debiasing Without Protected Attributes: Latent Concept Erasure from Textual Profiles"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.12088"
tags: ["去偏", "敏感属性", "H-SAL"]
---

# Debiasing Without Protected Attributes: Latent Concept Erasure from Textual Profiles

提出H-SAL，用自我描述文本作隐式信号做概念擦除，在无敏感属性标签下实现去偏。

[阅读原文](https://arxiv.org/abs/2606.12088)

## 内容

arXiv:2606.12088v2 Announce Type: replace
Abstract: Most fairness research in NLP assumes direct access to protected attributes such as gender, race, or nationality. In practice, however, such information is often unavailable due to privacy constraints, missing metadata, or legal restrictions, even though models may infer it from indirect textual cues. This raises a key question: can debiasing succeed without direct access to sensitive attributes? We propose H-SAL, which performs post-hoc concept and attribute erasure using self-description text as an implicit debiasing signal. To support this setting, we introduce a multi-domain Stack Exchange-based fairness benchmark for helpfulness prediction that includes both explicit and implicit signals, enabling comparison between standard debiasing with protected labels and debiasing without access to sensitive information. Across encoder and decoder-only language models, we find that implicit self-description provides a useful debiasing signal in many evaluated settings, sometimes achieving lower group disparity than explicit-label-based erasure, at a possible cost in helpfulness prediction accuracy. Our results broaden representation-level fairness research and provide a new benchmark for studying debiasing under realistic data constraints.
