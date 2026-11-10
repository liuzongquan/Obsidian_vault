---
title: "A Self-Evolving Defect Detection Framework for Industrial Photovoltaic Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.14869"
tags: ["SEPDD", "光伏检测", "mAP 91.5%"]
---

# A Self-Evolving Defect Detection Framework for Industrial Photovoltaic Systems

提出自演化光伏缺陷检测框架SEPDD，公开基准mAP50达91.5%，超过自主基线14.9个百分点、人类专家4.8个百分点。

[阅读原文](https://arxiv.org/abs/2603.14869)

## 内容

arXiv:2603.14869v4 Announce Type: replace
Abstract: Reliable photovoltaic (PV) power generation requires timely detection of module defects that may reduce energy yield, accelerate degradation, and increase lifecycle operation and maintenance costs during field operation. Electroluminescence imaging is therefore widely adopted for PV module inspection; however, automated defect detection in real operational environments remains challenging due to heterogeneous module geometries, low-resolution imaging conditions, subtle defect morphology, long-tailed defect distributions, and persistent data and label-space shifts from evolving inspection and labeling processes. These factors limit the robustness and long-term maintainability of conventional deep-learning inspection pipelines. To address these challenges, this paper proposes SEPDD, a Self-Evolving Photovoltaic Defect Detection framework designed for evolving industrial PV inspection scenarios. SEPDD integrates automated pipeline optimization with a trigger-driven evolution mechanism that re-optimizes the whole training/evaluation pipeline when deployment indicators (retraining failure, label evolution, environmental change, periodic maintenance) fire, enabling deployment-time adaptation to distribution shifts and newly emerging defect patterns. Experiments on a public PV defect benchmark and a private industrial dataset, both exhibiting severe class imbalance and significant domain shift, demonstrate SEPDD's effectiveness: it attains mAP50 of 91.5% on the public dataset and 49.5% on the private dataset, surpassing the autonomous baseline by 14.9% and human experts by 4.8% on the public dataset, and by 4.9% and 2.5%, respectively, on the private dataset; comparisons are limited to the two evaluated datasets and the studied baselines. By improving the robustness and adaptability of automated PV inspection, the proposed framework supports more reliable maintenance of distributed PV systems.
