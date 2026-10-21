---
title: "DiffEEG: A Self-Supervised Denoising Diffusion Model for Learning EEG seizure-related Representations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.11578"
tags: ["DiffEEG", "EEG癫痫检测", "扩散预训练"]
---

# DiffEEG: A Self-Supervised Denoising Diffusion Model for Learning EEG seizure-related Representations

提出9.6M参数自监督扩散预训练EEG基础模型DiffEEG，结合RL微调，二分类检测准确率81%、加权F1 85%。

[阅读原文](https://arxiv.org/abs/2607.11578)

## 内容

arXiv:2607.11578v2 Announce Type: replace-cross
Abstract: Deep learning for EEG-based seizure detection faces critical challenges: severe annotation scarcity and extreme class imbalance, where ictal events comprise less than 10\% of clinical recordings. We present DiffEEG, a 9.6M-parameter self-supervised foundation model that addresses both limitations through denoising diffusion pre-training and reinforcement learning (RL)-based fine-tuning. Pre-trained on 1.3M unlabeled segments from the Temple University Hospital Seizure Corpus (TUHSZ), DiffEEG learns generic neural representations via a 1D U-Net with multi-head self-attention. For downstream adaptation, a reinforced decision layer employs policy gradient optimization to directly maximize F1-score, prioritizing sensitivity to rare seizure events over overall accuracy. Under strict patient-wise evaluation (279 patients, Leave-One-Fold-Out), DiffEEG achieves 61\% accuracy and 59\% F1 for 4-class seizure subtyping, and 81\% accuracy with 85\% weighted F1 for binary detection, maintaining clinically viable seizure recall (59\%) despite extreme imbalance (6.7\% prevalence). Segment-level evaluation establishes an upper bound of 97.6\% accuracy, confirming strong architectural capacity. DiffEEG demonstrates that diffusion-based pre-training combined with metric-aware reinforcement learning enables clinically deployable seizure monitoring with minimal labeled data requirements.
