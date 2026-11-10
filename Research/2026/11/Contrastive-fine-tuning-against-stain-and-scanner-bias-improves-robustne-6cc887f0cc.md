---
title: "Contrastive fine-tuning against stain and scanner bias improves robustness and downstream performance across pathology foundation models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10093"
tags: ["SPECTRA", "病理基础模型", "LoRA"]
---

# Contrastive fine-tuning against stain and scanner bias improves robustness and downstream performance across pathology foundation models

提出SPECTRA对比后训练框架，用LoRA对齐多扫描仪/染色切片，提升病理模型鲁棒性与下游性能。

[阅读原文](https://arxiv.org/abs/2611.10093)

## 内容

arXiv:2611.10093v1 Announce Type: new
Abstract: Histopathology foundation models achieve strong performance across diverse downstream tasks, yet their representations have been shown to encode scanner- and site-specific biases, creating generalization gaps and potentially limiting real-world utility. We introduce SPECTRA (Scanner and Pathology Embedding Contrastive Tuning for Robust Alignment), a model-agnostic contrastive learning post-training framework which explicitly encourages scanner- and stain-robust representations, to optimize performance and generalization on downstream applications. Using parameter-efficient LoRA adapters trained on matched multi-scanner and multi-stain whole-slide images sourced from the PLISM dataset, our method aligns spatially corresponding regions across acquisition conditions (scanner, stain), using other locations within each candidate condition as negatives. SPECTRA improved PathoROB robustness index, gene-expression prediction on HEST, slide-level classification AUC on CPTAC, and held-out PLISM retrieval for every model. Overall tile-level classification on THUNDER also improved, with exceptions for segmentation and calibration tasks. We open-source our training and evaluation codebases and release adapters and model weights for selected backbones.
