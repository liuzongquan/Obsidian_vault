---
title: "Dem2TA: Beyond Pixels, Towards Perception"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27209"
tags: ["Dem2TA", "去马赛克", "任务导向ISP"]
---

# Dem2TA: Beyond Pixels, Towards Perception

提出Dem2TA，将保真监督的去马赛克纳入感知流程联合适配，合成COCO RAW上检测AP提升0.46点、分割IoU提升1.06点。

[阅读原文](https://arxiv.org/abs/2611.27209)

## 内容

arXiv:2611.27209v1 Announce Type: cross
Abstract: Task-oriented image signal processors (ISPs) adapt RAW-to-RGB processing for downstream perception. However, explicit demosaicing is often simplified, kept fixed, or optimized primarily for reconstruction quality, leaving this stage insufficiently integrated into task adaptation. We propose \textbf{Dem2TA}, a framework that incorporates fidelity-supervised demosaicing into the adaptation of the perception pipeline. Starting from a pretrained demosaicing model, we jointly adapt the reconstruction frontend and downstream network using reconstruction and task supervision, together with complementary semantic and task representation alignment. We then freeze the adapted frontend and jointly optimize a lightweight local ISP with the downstream model to refine task-specific rendering without changing the reconstructed linear RGB. Experiments on synthetic RAW detection and box-prompted segmentation demonstrate the effectiveness of representation-guided joint adaptation and subsequent local rendering. Evaluation on a manually verified real-capture dataset further supports transfer beyond synthetic inputs. Compared with TA-ISP on the same adapted foundation, Dem2TA improves detection AP by 0.46 points and segmentation IoU by 1.06 points on synthetic COCO RAW, and segmentation IoU by 0.63 points on real captures.
