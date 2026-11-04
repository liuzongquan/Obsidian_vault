---
title: "Metadata-Conditioned Audio Transformers for Adaptive Respiratory Sound Classification"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03769"
tags: ["AST", "SoftFiLM", "呼吸音分类"]
---

# Metadata-Conditioned Audio Transformers for Adaptive Respiratory Sound Classification

提出面向呼吸音分类的元数据条件化AST方法，SoftFiLM在ICBHI四类任务达64.11%、二类任务72.40%。

[阅读原文](https://arxiv.org/abs/2611.03769)

## 内容

arXiv:2611.03769v1 Announce Type: cross
Abstract: Respiratory sound classification from auscultation recordings is confounded by heterogeneous acquisition conditions, including recording device, auscultation site, and patient characteristics, that introduce systematic variability unrelated to the underlying pathology. Although such metadata is often available, existing approaches either ignore it or rely on na\"ive fusion strategies that do not model how distinct metadata sources influence different components of the acoustic representation.
We propose a family of metadata-conditioning mechanisms for the Audio Spectrogram Transformer (AST), progressing from gated residual fusion to Feature-wise Linear Modulation (FiLM) adapted to the Transformer architecture. We further introduce two novel variants: Token-Aware FiLM (TAFiLM), which applies distinct modulation to classification and patch tokens, and Soft-Factorized FiLM (SoftFiLM), which learns soft masks to align metadata factors with disentangled feature subspaces.
Experiments on the ICBHI benchmark demonstrate consistent gains across all conditioning strategies. SoftFiLM achieves 64.11% on the official 4-class task (+3.94% over the baseline) and 72.40% on the 2-class task, establishing a new state-of-the-art on the 2-class task and competitive performance on the 4-class benchmark.
