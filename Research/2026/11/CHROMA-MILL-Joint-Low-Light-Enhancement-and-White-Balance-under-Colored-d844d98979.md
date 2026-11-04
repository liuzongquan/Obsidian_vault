---
title: "CHROMA-MILL: Joint Low-Light Enhancement and White Balance under Colored Illumination"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04092"
tags: ["CHROMA-MILL", "低光增强", "白平衡"]
---

# CHROMA-MILL: Joint Low-Light Enhancement and White Balance under Colored Illumination

发布50场景RAW低光数据集，并提出联合低光增强与白平衡的CTI-Retinexformer。

[阅读原文](https://arxiv.org/abs/2611.04092)

## 内容

arXiv:2611.04092v1 Announce Type: new
Abstract: Capturing an image in a low-light environment produces a weak, noisy sensor signal. Low-light image enhancement (LLIE) aims to restore it. Auto white balance (AWB) is also required for every image, and the same noisy signal degrades its ability to infer the scene illuminant. LLIE is typically performed first, followed by AWB, but this strategy remains largely unexamined because existing low-light datasets span a narrow range of illuminants and lack illuminant ground truth for evaluating AWB. We address this with CHROMA-MILL, a RAW dataset of 50 scenes captured with a DSLR and smartphone under four calibrated illuminants at eleven intensity levels. Because light is additive, we blend these captures in the linear RAW domain to synthesize physically valid illuminant mixtures with exact chromaticity ground truth. Benchmarking on this data, we find joint correction is best, and introduce CTI-Retinexformer, which supervises an illumination map, a chromaticity prediction, and an illumination-invariant scene embedding, outperforming the best cascade by 0.7 dB PSNR$\_L$ and 1.1 $\Delta E\_{00}$.
