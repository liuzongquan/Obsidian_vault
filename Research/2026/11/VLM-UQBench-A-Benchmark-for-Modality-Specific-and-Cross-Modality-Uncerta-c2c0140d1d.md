---
title: "VLM-UQBench: A Benchmark for Modality-Specific and Cross-Modality Uncertainties in Vision Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.09214"
tags: ["VLM-UQBench", "不确定性量化", "模态不确定性"]
---

# VLM-UQBench: A Benchmark for Modality-Specific and Cross-Modality Uncertainties in Vision Language Models

构建区分图像、文本与跨模态不确定性的基准，发现UQ评分与幻觉的关联较弱且受回答长度干扰。

[阅读原文](https://arxiv.org/abs/2602.09214)

## 内容

arXiv:2602.09214v2 Announce Type: replace
Abstract: Uncertainty quantification (UQ) is essential for ensuring the safety and reliability of vision-language models (VLMs). A central challenge is to identify the source of uncertainty, whether it arises from the image, the text, or their interaction. We introduce VLM-UQBench, a benchmark for modality-specific and cross-modal data uncertainty in VLMs. It combines human-curated VizWiz subsets covering clean, image-, text-, and cross-modal uncertainty with a scalable perturbation pipeline comprising visual, textual, and cross-modal perturbations. We further introduce two metrics to assess how UQ scores respond to these perturbations and how their changes correlate with hallucinations. Using this framework, we systematically benchmark both LLM-based and VLM-specific UQ methods across nine VLMs and three datasets. Empirically, we find that (i) UQ performance varies substantially across uncertainty sources and VLMs; (ii) modality-specific uncertainty frequently co-occurs with hallucinations, yet changes in UQ scores only weakly track these failures; and (iii) we uncover response-length confounding in UQ evaluation, where seemingly effective uncertainty detectors may rely on simple answer-length cues. These findings highlight limitations in both current UQ methods and their evaluation, calling for more robust, modality-aware UQ approaches and more rigorous evaluation protocols that go beyond detection performance to assess the reliability of uncertainty signals.
