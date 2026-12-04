---
title: "A Generalist World Model of Human Anatomy from Sparse Medical Observations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04833"
tags: ["VESALIUS", "解剖世界模型", "14亿参数"]
---

# A Generalist World Model of Human Anatomy from Sparse Medical Observations

发布14亿参数通用解剖世界模型VESALIUS，基于54万余检查数据预训练，118项对比全部优于45种已发表方法。

[阅读原文](https://arxiv.org/abs/2612.04833)

## 内容

arXiv:2612.04833v1 Announce Type: cross
Abstract: Medical images provide partial observations of human anatomy, yet whether artificial intelligence can model the underlying anatomy of an individual patient from incomplete observations remains largely unexplored. Here we introduce VESALIUS, a generalist anatomical world model that infers a spatially grounded, patient-specific anatomical state from sparse medical observations. This shared representation supports prediction of unobserved views across space, imaging conditions and time, clinical measurement, reliability assessment and acquisition guidance. The 1.4-billion-parameter model was pretrained on 918,998 single-acquisition records and 60,302 multi-examination sets from 547 datasets spanning 18 anatomical regions, the whole body and seven imaging categories. VESALIUS performed better in all 118 reported head-to-head comparisons with 45 published methods under sparse-input conditions. From six brain magnetic resonance imaging (MRI) slices spaced 30 mm apart, peak signal-to-noise ratio (PSNR) was 4.77-6.35 dB higher than with three established methods. From three cardiac cine MRI views, left ventricular ejection fraction was estimated with a mean absolute error of 2.47 percentage points relative to automated measurements of complete examinations. Examination-level reliability scores correlated with observed PSNRs (Spearman's $\rho$=0.86-0.95 across 16 settings). In retrospective slice-selection experiments, two additional slices selected using model-derived scores reduced volume-measurement errors by up to 56% relative to largest-gap sampling. These findings establish a foundation for anatomical world modelling that connects what can be inferred about a patient with what should be observed next. Supplementary materials, an interactive demonstration and an introductory video are available on the project page: https://vesalius.pai-healthcare.com.
