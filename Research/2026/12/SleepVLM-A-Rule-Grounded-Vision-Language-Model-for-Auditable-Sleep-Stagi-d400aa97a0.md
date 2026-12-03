---
title: "SleepVLM: A Rule-Grounded Vision-Language Model for Auditable Sleep Staging"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.26738"
tags: ["SleepVLM", "睡眠分期", "规则可审计"]
---

# SleepVLM: A Rule-Grounded Vision-Language Model for Auditable Sleep Staging

提出规则接地的视觉语言睡眠分期模型，输出AASM规则与可审计理由，并发布MASS-EX数据集。

[阅读原文](https://arxiv.org/abs/2603.26738)

## 内容

arXiv:2603.26738v5 Announce Type: replace-cross
Abstract: Sleep staging is essential for sleep assessment and disorder diagnosis. In recent years, automatic sleep staging systems have achieved accuracy approaching that of human experts, but the black-box nature of their predictions hinders clinical trust and adoption. Existing interpretability methods offer partial insight into model behavior, but their outputs still require expert reinterpretation and do not provide a direct basis for auditing individual predictions. We present SleepVLM, a vision-language model that casts sleep staging as visual reasoning over rendered polysomnography waveform images. For each epoch, SleepVLM outputs a stage together with the applicable American Academy of Sleep Medicine rules and an auditable rationale. The model is trained using a two-stage framework: waveform-perceptual pre-training followed by rule-grounded supervised fine-tuning over a mixture of fine-grained and coarse annotations. Experiments on four test sets show that SleepVLM achieves classification performance comparable to state-of-the-art methods. An automated rule audit shows that the rationales affirm the stage-defining criteria, and two trained sleep technologists gave them mostly good or excellent ratings. Attention and occlusion analyses show that the model relies mainly on the channels and epochs that the rules indicate. By coupling comparable performance with transparent, rule-grounded rationales, SleepVLM may improve the auditability of automated sleep staging in clinical workflows. To facilitate further research, we construct and release MASS-EX, an expert-annotated dataset for rule-grounded sleep staging with rule annotations and, for a subset of epochs, rationales. The code, model weights, and dataset are publicly available at https://github.com/Deng-GuiFeng/SleepVLM.
