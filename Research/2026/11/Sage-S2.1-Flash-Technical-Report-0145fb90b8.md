---
title: "Sage S2.1 Flash Technical Report"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21072"
tags: ["Sage模型", "320B MoE", "科学推理"]
---

# Sage S2.1 Flash Technical Report

发布Sage S1.5 Flash技术报告：320B MoE通用模型，含分子与序列专用编码器，在OfficeQA Pro等基准居首。

[阅读原文](https://arxiv.org/abs/2611.21072)

## 内容

arXiv:2611.21072v1 Announce Type: new
Abstract: We introduce Sage S1.5 Flash, a 320-billion-parameter general-purpose mixture-of-experts model designed to reason over scientific evidence and act in interactive environments. Sage Sci-Perception uses dedicated encoders for molecular graphs and biological sequences and represents spectra as ordered patches of measurements. Modality-specific projectors map these representations into the input space of a shared backbone, which processes them alongside text and images. To develop the model's agent capabilities, we construct verifiable environments for tool use, search, and coding, as well as specialized workflows involving machine learning experiments and scientific software. Task completion is checked against execution results, changes in environment state, or submitted artifacts. We evaluate Sage S1.5 Flash on 33 benchmarks across seven domains. In the primary comparison against five baselines, it ranks first on OfficeQA Pro (72.2), MLE-bench Lite (90.3 HumanRank), Harvey LAB, and SpreadsheetBench~2, and second on OSWorld-Verified (85.2), WebArena-Verified (67.6), and DeepResearch Bench~II (54.2). These results show particular strengths in using documentary evidence, producing verifiable workbooks, and carrying out machine learning tasks, alongside competitive performance in desktop and browser workflows that require the model to act on visual feedback.
