---
title: "CryoAtlas: A Large Curated Dataset and Unified Benchmark for Cryo-EM Atomic Model Building"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41411"
tags: ["CryoAtlas", "冷冻电镜", "原子建模型"]
---

# CryoAtlas: A Large Curated Dataset and Unified Benchmark for Cryo-EM Atomic Model Building

发布CryoAtlas数据集与统一基准，含17809条图-模型-序列条目与618个评测目标，并对比Phenix与AlphaFold3。

[阅读原文](https://arxiv.org/abs/2610.41411)

## 内容

arXiv:2610.41411v1 Announce Type: new
Abstract: Deep learning has accelerated automated atomic model building from cryo-EM maps, yet progress remains limited by the lack of large, high-quality datasets and standardized evaluation benchmarks. We address this gap by introducing CryoAtlas, a rigorously curated dataset and unified benchmark for density-guided atomic model building of protein chains. By integrating and filtering EMDB and PDB entries (up to March 2026), CryoAtlas provides 17,809 map-model-sequence entries, including a curated 16,657-entry training split. From this resource, we construct a 618-target benchmark with a shared evaluation protocol that jointly assesses structural accuracy, model-to-map fit, and stereochemical validity. Using this framework, we benchmark state-of-the-art learning-based methods against Phenix and AlphaFold3, comprehensively analyzing the impact of map resolution, sequence length, protein category and sequence identity on modeling accuracy. As a case study, retraining the ModelAngelo CNN component on CryoAtlas improves performance on the benchmark. CryoAtlas provides an open, reproducible foundation for future cryo-EM atomic model building research. Project details and resource release updates are available at https://oulling.github.io/cryoatlas/.
