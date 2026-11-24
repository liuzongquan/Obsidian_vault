---
title: "Benchmarking Geospatial Foundation Models Against a Supervised Baseline for Fine-Grained Alpine Habitat Change Detection with Very High-Resolution Imagery and LiDAR"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.00073"
tags: ["地理基础模型", "栖息地检测", "遥感"]
---

# Benchmarking Geospatial Foundation Models Against a Supervised Baseline for Fine-Grained Alpine Habitat Change Detection with Very High-Resolution Imagery and LiDAR

在高山栖息地变化检测中对比五个地理基础模型与两个监督U-Net，仅Clay v1.0小幅领先Transformer U-Net。

[阅读原文](https://arxiv.org/abs/2511.00073)

## 内容

arXiv:2511.00073v2 Announce Type: replace
Abstract: Geospatial foundation models (GFMs) are proposed for operational Earth observation but benchmarked mostly on urban and agricultural data, so their value and limitations for fine-grained ecological monitoring, with fuzzy class boundaries and severe class imbalance, are largely untested. We benchmark five GFMs (Clay v1.0, Clay v1.5, Prithvi-EO-2.0, DOFA, TerraMind) against two supervised U-Net baselines, one with a transformer (MiT-B2) and one with a convolutional (ResNet-50) encoder, for post-classification habitat change detection in Ges\"ause National Park, Austria. All models are trained with three seeds on 2013 expert-interpreted labels (23 habitat classes), using very high-resolution RGB and near-infrared aerial imagery and a normalised digital surface model (nDSM) derived from airborne light detection and ranging (LiDAR). Applied to 2019 imagery and 2020 LiDAR, their predictions are compared with the 2013 reference to yield change maps with eight transition classes plus no change. All five GFMs are robustly ahead of the convolutional U-Net, but so is the transformer U-Net, which only Clay v1.0 exceeds, by a small margin (multi-class change macro IoU 0.233 vs. 0.209) whose paired 95% confidence interval (+0.001 to +0.045) nearly includes zero. Adding the nDSM helps every model, but mostly in the canopy-cover classes, whose reference labels are themselves LiDAR-derived. Rare or heterogeneous transitions remain poorly detected by every model. Rule-based post-processing defined with the Ges\"ause National Park administration converts the predictions into polygon-structured, ecologically plausible change maps that meet the park's data standards, with little effect on pixel accuracy (multi-class macro IoU -0.03 to +0.04) but lower recall for forest density loss and setback; the maps are therefore suited to flagging candidate changes for expert verification rather than to unsupervised use.
