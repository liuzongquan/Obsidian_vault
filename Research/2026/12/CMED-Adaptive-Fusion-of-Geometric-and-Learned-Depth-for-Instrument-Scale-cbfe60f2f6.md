---
title: "CMED: Adaptive Fusion of Geometric and Learned Depth for Instrument-Scaled Endoscopy"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40751"
tags: ["CMED", "内窥镜深度", "几何融合"]
---

# CMED: Adaptive Fusion of Geometric and Learned Depth for Instrument-Scaled Endoscopy

提出CMED，用鲁棒尺度对齐融合几何深度与VGGT预测，并按器械尺寸恢复内窥镜毫米尺度。

[阅读原文](https://arxiv.org/abs/2611.40751)

## 内容

arXiv:2611.40751v1 Announce Type: new
Abstract: Geometric reconstruction and pretrained multi-view depth networks provide complementary evidence about endoscopic surfaces, but differences in depth scale and scene-dependent errors make them difficult to combine. We present CMED, a pipeline that aligns a correspondence-based geometric depth map with a VGGT prediction through a robust multiplicative scale, predicts a single fusion weight per reference image, and recovers millimeter scale from an annotated instrument of known size. The fusion gate pairs a fully fine-tuned DINOv2 RGB encoder with a compact depth encoder and is supervised with a median-scale-aligned absolute relative error that matches the scale convention of the evaluation metric. On a group-separated development split of C3VD and SCARED, this supervision term reduces validation AbsRel from 0.10371 to 0.07884, compared with 0.10894 for fixed-weight fusion. The gain is concentrated on C3VD, while SCARED worsens slightly. A ground-truth-assisted weight search reaches 0.06422, showing that better weight selection on the same candidate maps is possible. We further apply the complete pipeline to 18 clinical image groups, producing instrument-scaled depth maps and documenting their failure modes. Evaluation on independent held-out groups and against metric clinical references is the next step before clinical accuracy can be claimed.
