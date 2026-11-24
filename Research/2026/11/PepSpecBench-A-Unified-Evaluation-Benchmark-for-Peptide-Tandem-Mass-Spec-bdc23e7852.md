---
title: "PepSpecBench: A Unified Evaluation Benchmark for Peptide Tandem Mass Spectrometry Prediction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.01945"
tags: ["PepSpecBench", "质谱预测", "基准测试"]
---

# PepSpecBench: A Unified Evaluation Benchmark for Peptide Tandem Mass Spectrometry Prediction

提出PepSpecBench统一评测肽段串联质谱预测，规范预处理、防泄漏切分并测试零样本域偏移鲁棒性。

[阅读原文](https://arxiv.org/abs/2605.01945)

## 内容

arXiv:2605.01945v2 Announce Type: replace-cross
Abstract: Tandem mass spectrometry provides a high-throughput framework for identifying and quantifying proteins in complex biological samples. In computational proteomics, predicting peptide MS/MS spectra is a critical task, enabling downstream applications such as large-scale peptide identification and quantification. While deep learning architectures have substantially improved prediction accuracy, three evaluation challenges obscure the true progress of the field. First, inconsistent data preprocessing and incompatible model output spaces hinder fair model comparison. Second, flawed data splitting strategies can permit hidden sequence leakage and inflate reported performance. Third, existing evaluations typically lack systematic assessment of heterogeneous zero-shot domain shift and robustness to collision energy and precursor charge. To address these challenges, we propose PepSpecBench, a unified benchmark for peptide MS/MS spectrum prediction. The main leaderboard scores all six predictors on a shared b/y fragmention intensity subtask, so their outputs are directly comparable. PepSpecBench standardizes data preprocessing across complementary public datasets, enforces a strict backbone-disjoint splitting strategy to prevent exact backbone overlap across partitions, and evaluates diverse architectures within a shared fragment-ion representation space. It further introduces a heterogeneous zero-shot domainshift suite and metadata perturbation probes to assess robustness and whether models respond to fragmentation-relevant experimental conditions. Across six representative models, we uncover changes in model rankings across training sources and external test subsets, along with differences in their responses to collision-energy and precursor-charge perturbations. Code and data are available at https://github.com/zwYang2004/PepSpecBench.
