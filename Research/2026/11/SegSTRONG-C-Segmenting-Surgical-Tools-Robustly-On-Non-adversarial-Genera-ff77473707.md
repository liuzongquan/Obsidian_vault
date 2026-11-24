---
title: "SegSTRONG-C: Segmenting Surgical Tools Robustly On Non-adversarial Generated Corruptions -- An EndoVis'24 Challenge"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 64
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2407.11906"
tags: ["SegSTRONG-C", "手术器械分割", "鲁棒性"]
---

# SegSTRONG-C: Segmenting Surgical Tools Robustly On Non-adversarial Generated Corruptions -- An EndoVis'24 Challenge

介绍EndoVis'24手术器械分割鲁棒性挑战，用反事实重放生成配对干净与损坏样本，冠军DSC达0.9394。

[阅读原文](https://arxiv.org/abs/2407.11906)

## 内容

arXiv:2407.11906v4 Announce Type: replace
Abstract: Surgical data science has seen rapid advancement with the excellent performance of end-to-end deep neural networks (DNNs). Despite their successes, DNNs have been proven susceptible to minor ``corruptions,'' substantially impairing the model's performance, introducing a major concern for the translation of cutting-edge technology, especially in high-stakes scenarios. We introduce the SegSTRONG-C challenge dedicated to better understanding model deterioration under unforeseen but plausible non-adversarial ``corruption'' and the capabilities of contemporary methods that seek to improve it. Built on a dataset generated through counterfactual robotic replay, SegSTRONG-C provides paired clean and ``corrupted'' samples, enabling reproducible evaluation of model robustness. Participants are challenged to train tool segmentation algorithms on ``uncorrupted'' data and evaluate them on ``corrupted'' test domains for the binary robot tool segmentation task. Through comprehensive baseline experiments and participating submissions from widespread community engagement, SegSTRONG-C reveals key themes for model failure and identifies promising directions for improving robustness. The challenge winners achieved an average of 0.9394 DSC and 0.9301 NSD across the unreleased test sets with ``corruption'' types: bleeding, smoke, and low brightness. This highlights how prior knowledge, customized training strategies, and architectural choice can be leveraged to improve robustness. In conclusion, the SegSTRONG-C challenge has identified practical approaches for enhancing model robustness. However, most approaches rely on conventional techniques that have known limitations. Looking ahead, we advocate for expanding intellectual diversity and creativity in non-adversarial robustness beyond data augmentation.
