---
title: "AdaOPD: Mitigating Language-Style Gap in On-Policy Distillation for Medical VLM Post-Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02892"
tags: ["AdaOPD", "在线策略蒸馏", "医学VLM"]
---

# AdaOPD: Mitigating Language-Style Gap in On-Policy Distillation for Medical VLM Post-Training

提出AdaOPD自适应加权蒸馏缓解语言风格差导致的坍塌，胸片报告生成指标最优。

[阅读原文](https://arxiv.org/abs/2612.02892)

## 内容

arXiv:2612.02892v1 Announce Type: cross
Abstract: Distilling specialist medical vision-language models (VLMs) can transfer radiology report generation and visual question answering (VQA) to a single compact model. On-policy distillation (OPD) gives the student token-level feedback on its own responses. For a specialist teacher, this feedback mixes the effect of visual evidence with a mismatch in the writing style between the student and teacher. When distilling a radiology report generator into a small general-purpose VLM, standard OPD collapses into repetition within a few steps and produces lower-quality reports than offline distillation. We score the same student-generated tokens with and without the image. The change in the teacher's score measures the image's contribution, while the difference that remains under image-free teacher scoring defines the language-style gap. For the report teacher this distance is 3.05 nats per token and dominates the signal. With such a gap, repeating earlier text results in smaller penalties, and the OPD loss falls even when the report degenerates. We propose AdaOPD, which adaptively weights OPD and supervised fine-tuning (SFT) on teacher outputs. One additional image-free teacher pass estimates the language-style gap on student rollouts. AdaOPD gives supervised training on teacher-generated reports more weight when the gap is large and shifts weight toward OPD as the gap narrows. On chest X-ray report generation, AdaOPD achieves the best 1/RadCliQ on MIMIC-CXR and IU X-ray among evaluated methods, including standard OPD, GKD, offline distillation, and fixed-schedule mixtures. In joint training for radiology report generation and VQA, AdaOPD uses only the report teacher's outputs for SFT and achieves the highest report score among evaluated methods while preserving VQA accuracy. It also adds report generation capability to a VQA-trained student in a setting where standard OPD collapses.
