---
title: "Retrieval-Grounded Multi-View Reasoning for Clinically Reliable Radiology Report Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09993"
tags: ["RG-MVR", "放射报告生成", "检索增强"]
---

# Retrieval-Grounded Multi-View Reasoning for Clinically Reliable Radiology Report Generation

提出RG-MVR检索增强多视角证据推理框架生成胸片报告，在MIMIC-CXR上临床标签F1为0.483、BLEU-4为0.118，外部小队列泛化明显下降。

[阅读原文](https://arxiv.org/abs/2611.09993)

## 内容

arXiv:2611.09993v1 Announce Type: new
Abstract: Chest radiograph report generation is hampered by retrieved reports that resemble the current image but are clinically inconsistent with it, and by diagnostic-label imbalance. We present RG-MVR, a retrieval-grounded framework comprising Retrieval-Augmented Evidence Grounding, which combines dense memory summaries with visually gated sparse retrieved evidence; Adaptive Multi-view Evidential Reasoning, which weights image, memory, and retrieved evidence per case; and a Clinical Prompt Learner, which models finding mention separately from positive, negative, or uncertain status. On MIMIC-CXR, RG-MVR achieved a clinical-label F1 of 0.483 and a BLEU-4 of 0.118 (IU X-ray: 0.202 and 0.110). In an exploratory external cohort of 22 examinations, clinical-label agreement declined markedly (F1, 0.071) and unsupported statements remained common, although physicians found fewer unsupported temporal comparisons (9 vs. 20 cases) and device-related statements (7 vs. 15) than with the baseline. Evidence-aware retrieval and structured diagnostic prompting may reduce specific reporting errors, but broader external validation is required.
