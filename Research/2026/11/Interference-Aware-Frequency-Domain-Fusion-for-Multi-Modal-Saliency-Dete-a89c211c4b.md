---
title: "Interference-Aware Frequency-Domain Fusion for Multi-Modal Saliency Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37120"
tags: ["FMRR", "多模态显著性", "频域路由"]
---

# Interference-Aware Frequency-Domain Fusion for Multi-Modal Saliency Detection

提出FMRR频域模态可靠性路由，在融合前调节双模态贡献，抑制退化输入干扰。

[阅读原文](https://arxiv.org/abs/2611.37120)

## 内容

arXiv:2611.37120v1 Announce Type: new
Abstract: RGB-depth (RGB-D) and RGB-thermal (RGB-T) salient object detection (SOD) exploit complementary sensing, but degraded inputs can introduce unreliable structures and misleading responses into cross-modal fusion. We address this interference with Frequency-Domain Modality Reliability Routing (FMRR), a lightweight, architecture-preserving pre-fusion contribution-routing interface for existing bimodal SOD detectors. FMRR jointly observes normalized Fourier-amplitude statistics from both inputs and allocates two relative participation weights under a fixed budget. The weights scale the complete feature hierarchies, while sample-level modality dropout (MD) trains one shared detector for complete, RGB-only, and auxiliary-only inputs via the original SOD objective. Matched comparisons show that combining MD and FMRR improves complete-input prediction and single-modality fallback. Under identical MD training, FMRR comes within 0.010 $S\_m$ of an availability-flag hard gate on missing inputs and improves over alternative mechanisms on nonzero and degraded inputs. Its weights track degradation severity and the per-sample advantage of independently trained single-modality detectors. Experiments cover three RGB-T and five RGB-D benchmarks using ConTriNet, LSNet, DFM-Net, and VST-T++. On ConTriNet, the complete-input RGB-D means are 0.901 $S\_m$, 0.942 adaptive E-measure, 0.898 adaptive F-measure, and 0.037 MAE, with at most 249,458 additional parameters. These results show that regulating modality contributions before fusion improves prediction while suppressing interference from unreliable inputs.
