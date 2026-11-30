---
title: "Foundation models for discovering robust biomarkers of neurological disorders from dynamic functional connectivity"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.22018"
tags: ["RE-CONFIRM", "脑功能连接", "生物标志物"]
---

# Foundation models for discovering robust biomarkers of neurological disorders from dynamic functional connectivity

提出RE-CONFIRM评估脑基础模型生物标志物稳健性，并用Hub-LoRA提升神经生物学合理性。

[阅读原文](https://arxiv.org/abs/2604.22018)

## 内容

arXiv:2604.22018v2 Announce Type: replace-cross
Abstract: Several brain foundation models (FM) have recently been proposed to predict brain disorders by modelling dynamic functional connectivity (FC). While they demonstrate remarkable model performance and zero- or few-shot generalization, the salient features identified as potential biomarkers are yet to be thoroughly evaluated. We propose RE-CONFIRM, a framework for evaluating the robustness of potential biomarker candidates elucidated by deep learning (DL) models including FMs. Experiments across five datasets covering Autism Spectrum Disorder (ASD), Attention-deficit Hyperactivity Disorder (ADHD), and Alzheimer's Disease (AD), including two external validation datasets, showed that commonly used performance metrics provide an intuitive assessment of predictive performance but are insufficient to evaluate the robustness of the identified biomarkers. RE-CONFIRM metrics revealed that simply finetuning FMs leads to models that fail to capture regional hubs effectively, even in disorders where hubs are known to be implicated, such as ASD and ADHD. In view of this, we propose Hub-LoRA (Low-Rank Adaptation) as a fine-tuning technique that enables FMs to achieve better performance than customised DL models but also produce neurobiologically plausible biomarkers supported by meta-analyses. RE-CONFIRM is generalizable and can be easily applied to ascertain the robustness of DL models trained on functional MRI datasets. Code is available at: https://github.com/SCSE-Biomedical-Computing-Group/RE-CONFIRM.
