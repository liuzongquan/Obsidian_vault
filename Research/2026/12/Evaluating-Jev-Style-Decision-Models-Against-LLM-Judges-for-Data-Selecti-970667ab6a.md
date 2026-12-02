---
title: "Evaluating Jev-Style Decision Models Against LLM Judges for Data Selection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01182"
tags: ["Jev决策模型", "LLM评审", "数据选择"]
---

# Evaluating Jev-Style Decision Models Against LLM Judges for Data Selection

比较Jev式决策模型与LLM评审的数据选择校准，发现所有评分器高估入选数据质量，开源模型未复现闭源Jev校准。

[阅读原文](https://arxiv.org/abs/2612.01182)

## 内容

arXiv:2612.01182v1 Announce Type: new
Abstract: Jev-style typed decision models return a probability distribution over the options of a typed question in a single forward pass, and are promoted as usable without task-specific training, calibrated, and cheap to run. The only Jev model is closed-source, yet open-source reconstructions and similar System One models have followed, and these models are increasingly used in place of LLM judges. They have been compared with LLM judges on accuracy and agreement, but whether their probabilities predict the quality of the data they select, measured against human labels that keep annotator disagreement, has not been tested. We study this question for high-quality data selection, a basic task in which LLM judges are widely used. On two datasets, we compare hosted Jev, four open Jev-style models, their own backbone LLMs used as option readouts and as generative judges, and a large LLM judge, and measure whether the probability a scorer assigns to the data it selects matches the share of annotators who judge that data good. Every scorer overstates the quality of its top-quarter selection. The open models are not reliably more faithful than their backbones and do not reproduce hosted Jev's calibration, and the large LLM judge is more faithful than hosted Jev. Platt scaling on 100 calibration items brings every scorer's mean selection calibration error below 0.05, and on the full calibration split only 3 of 54 tested differences remain significant. Hosted Jev selects data at least as well as the large LLM judge at a fraction of its API cost, but so does the option readout of an open 4--12B backbone LLM, which, like an open Jev-style model, avoids generation and runs at comparable latency. The efficiency advantage is therefore consistent with single-pass scoring rather than with decision fine-tuning.
