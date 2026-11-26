---
title: "A Cardiorespiratory Foundation Model Pretrained on Ten Physiological Signals for Perioperative and Critical Care"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.15004"
tags: ["CARMEN", "生理信号", "基础模型"]
---

# A Cardiorespiratory Foundation Model Pretrained on Ten Physiological Signals for Perioperative and Critical Care

发布CARMEN编码器，在十种心肺波形227万模态小时上无标签预训练，19项任务中多数超越专用模型。

[阅读原文](https://arxiv.org/abs/2611.15004)

## 内容

arXiv:2611.15004v2 Announce Type: replace-cross
Abstract: Arterial, venous, pulmonary artery, and intracranial pressures and ventilator waveforms guide decisions in operating rooms and intensive care units, yet foundation models for physiological waveforms rely almost entirely on the electrocardiogram and photoplethysmogram. We present the CArdio-Respiratory Multi-modal ENcoder (CARMEN), a single encoder pretrained without labels on ten cardiorespiratory waveforms (2.27 million modality-hours). CARMEN accepts any combination of co-recorded signals at variable lengths. A conditioning mechanism, LSCNorm, restores the absolute signal level removed by normalization; in a matched ablation, replacing it with standard normalization lowered the AUROC for intraoperative hypotension by 0.11. Across 19 tasks from Korean and US cohorts, the frozen encoder significantly outperformed both supervised models in 12 of the 15 tasks on which they were evaluated. It outperformed three pretrained foundation models on 14--17 of 19 tasks, and none of them exceeded it on any task. Given the electrocardiogram or photoplethysmogram alone, it matched or exceeded the signal-specific foundation models in most comparisons, and the performance was largely preserved even after removing the secondary channels.
