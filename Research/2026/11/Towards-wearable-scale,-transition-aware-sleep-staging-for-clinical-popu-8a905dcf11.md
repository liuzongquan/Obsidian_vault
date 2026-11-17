---
title: "Towards wearable-scale, transition-aware sleep staging for clinical populations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21040"
tags: ["SleepGPT", "睡眠分期", "知识蒸馏"]
---

# Towards wearable-scale, transition-aware sleep staging for clinical populations

提出教师-学生框架，用25%标注的SleepGPT蒸馏31k参数因果CNN-GRU做临床人群睡眠分期，F1提升3.2至7.6点。

[阅读原文](https://arxiv.org/abs/2611.21040)

## 内容

arXiv:2611.21040v1 Announce Type: cross
Abstract: Automatic sleep staging models are predominantly developed on healthy sleepers and generalize poorly to clinical populations with fragmented sleep. Across three cohorts (patients with stroke, isolated REM sleep behaviour disorder, and other sleep disorders), we observe 2-3x more awakenings per hour, nearly twice as much N1, and less REM sleep than in healthy sleepers. We propose a label-efficient teacher-student framework for wearable-scale sleep staging. SleepGPT (136M parameters), adapted using labels from 25% of training patients, supervises a causal CNN-GRU (31k parameters; 122 KB) that stages EEG, EOG, or both in real time. We introduce Gcv-TAD, a new black-box transition-aware distillation loss. It emphasizes uncommon stage transitions while discounting those that vary across patients, using a prior estimated from labelled patients. In patient-wise 10-fold cross-validation, Gcv-TAD improves per-patient macro F1 over supervised training on the same labels by +3.2 to +7.6 points on average. Gains are largest on N1, and performance approaches full-label training.
