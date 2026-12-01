---
title: "FennecSeg: Compact CT Segmentation Models that Match TotalSegmentator at a Fraction of the Compute"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38223"
tags: ["FennecSeg", "CT分割", "紧凑模型"]
---

# FennecSeg: Compact CT Segmentation Models that Match TotalSegmentator at a Fraction of the Compute

发布18M参数轻量CT分割模型系列，与TotalSegmentator精度差0.005 Dice内且快1.5至3.9倍。

[阅读原文](https://arxiv.org/abs/2611.38223)

## 内容

arXiv:2611.38223v1 Announce Type: new
Abstract: We present FennecSeg, a family of compact 3D segmentation models for CT and an open library to run them. Each FennecSeg model covers one group of anatomical structures with a small residual-encoder U-Net (18.0M parameters, 72 MB), is trained on the public TotalSegmentator dataset on a single consumer GPU (15.3 to 19.5 GPU hours for a new group warm-started from an existing model), and runs entirely on the GPU at inference. On the 109 scans of the TotalSegmentator test split and an NVIDIA RTX 4070, the 14-structure abdominal model reaches a Dice score of 0.884 in 1.16 s per scan with at most 4.2 GB of GPU memory, including a small-piece filter chosen on validation scans, the spine model (vertebrae and sacrum) reaches 0.894 in 1.20 s, and the thorax model (five lung lobes, trachea and heart) 0.917 in 1.10 s. We compare them with TotalSegmentator v3.1, which segments 117 structures with one network and nnU-Net's new streaming inference (1.76 to 4.30 s per scan; Dice 0.881 on the abdomen, 0.898 on the spine and 0.921 on the thorax), and with TotalSegmentator's earlier networks run in the same GPU pipeline as FennecSeg, which separates the contribution of the model from that of the pipeline. FennecSeg is within 0.005 Dice of TotalSegmentator v3.1 on all three groups (on the abdomen, 0.003 above v3.1 out of the box and 0.003 below it with the same filter), at 1.5 to 3.9 times lower time per scan for the structures it covers, and with less GPU memory for the abdominal and thorax models. The library reads NIfTI and DICOM at any resolution and orientation, needs neither TotalSegmentator nor nnU-Net, and loads versioned models by name. Code and weights (Apache-2.0): https://github.com/pycadd/FennecSeg and https://huggingface.co/amine0110/fennecseg.
