---
title: "Panda Diplomacy: Sensor-level Representation Learning across High-Energy and Nuclear Physics"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.00611"
tags: ["粒子物理", "自监督学习", "传感器表征"]
---

# Panda Diplomacy: Sensor-level Representation Learning across High-Energy and Nuclear Physics

提出Panda V2在四类探测器上学习传感器级表征，sPHENIX用少700倍标签超过现有基础模型。

[阅读原文](https://arxiv.org/abs/2609.00611)

## 内容

arXiv:2609.00611v3 Announce Type: replace-cross
Abstract: Foundation models trained on raw sensor data are increasingly being developed for particle and nuclear physics, but existing approaches have largely been designed and evaluated for individual detector technologies, and whether a common self-supervised learning framework can generalize across different detectors remains an open question. We introduce Panda V2, a simplified encoder, a refined self-distillation objective, and a new fine-tuning recipe for learning dense, sensor-level representations. We apply it independently, with limited modifications, to four qualitatively different detectors: a liquid argon time projection chamber (LArTPC), the sPHENIX collider TPC, a water Cherenkov detector, and the NEXT high-pressure xenon TPC. With frozen encoders and lightweight heads, the models achieve state-of-the-art or competitive performance in semantic segmentation, instance segmentation, event classification, and kinematics regression, often with orders of magnitude fewer labeled events than existing methods. On sPHENIX, Panda V2 exceeds a recent foundation model's particle identification performance with 700x fewer labeled events; on the LArTPC, a linear probe trained with 100 labeled events outperforms the corresponding Panda V1 probe trained with any number of labels. We further perform a cross-detector transfer learning study, finding that an encoder pretrained on one detector recovers 83-98% of the in-domain performance on three of the four detectors. Finally, we show that the learned representations encode physically meaningful quantities (e.g., energy loss rate) not provided during pretraining. These results establish a common pretraining and adaptation framework for developing sensor-level foundation models across diverse particle detector technologies.
