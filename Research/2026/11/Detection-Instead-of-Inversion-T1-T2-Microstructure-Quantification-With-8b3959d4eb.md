---
title: "Detection Instead of Inversion: T1-T2 Microstructure Quantification With Detection Transformers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 66
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01790"
tags: ["DETR", "T1-T2 MRI", "微观结构定量"]
---

# Detection Instead of Inversion: T1-T2 Microstructure Quantification With Detection Transformers

论文将T1-T2微结构定量视为目标检测任务，用DETR直接预测T1/T2/信号占比，仿真数据mAP@10达76.8%。

[阅读原文](https://arxiv.org/abs/2611.01790)

## 内容

arXiv:2611.01790v1 Announce Type: new
Abstract: T1-T2 correlation MRI has strong potential to quantify microstructural compartments without imposing a biological model. Traditionally, full T1-T2 spectra per voxel are reconstructed with an ill-conditioned and time-consuming Inverse Laplace Transform. We propose to view this challenge as an object detection task: A Detection Transformer (DETR) takes 64 TI/TE signals and directly predicts a set of compartments specified by T1, T2, and signal fraction. We achieve a mean average precision mAP@10 of 76.8% on simulated data, outperforming both our previous model design (53.8%) and regularized NNLS (66.1%). We show that our DETR approach outperforms NNLS in almost every setting across compartment count, compartmental signal fraction, and SNR. Reconstruction is orders of magnitude faster than NNLS. The results are fully reproducible from our public code: github.com/SebastianEndtTHI/t1t2-detr
