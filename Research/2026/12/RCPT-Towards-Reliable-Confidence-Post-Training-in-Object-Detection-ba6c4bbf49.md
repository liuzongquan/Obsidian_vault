---
title: "RCPT: Towards Reliable Confidence Post-Training in Object Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05020"
tags: ["置信度后训练", "目标检测", "校准"]
---

# RCPT: Towards Reliable Confidence Post-Training in Object Detection

RCPT利用多检测路径对预测正确性做路径特定监督，同时改善置信度校准与检测性能且无额外推理开销。

[阅读原文](https://arxiv.org/abs/2612.05020)

## 内容

arXiv:2612.05020v1 Announce Type: new
Abstract: Confidence scores are fundamental to object detection. Improving confidence reliability therefore offers a general opportunity to enhance detection performance and benefit a wide range of applications. To this end, we propose Reliable Confidence Post-Training (RCPT), a general post-training framework that exploits diverse detection paths to provide complementary, path-specific supervision of prediction correctness. By optimizing confidence scores through proper scoring rules, RCPT improves both confidence reliability and the discrimination between correct and false detections. Extensive experiments across diverse detector architectures, modalities, and detection tasks demonstrate simultaneous improvements in confidence calibration and detection performance. These improvements also benefit downstream applications that rely on detection confidence. With modest additional training costs and no additional inference-time overhead, RCPT provides a readily transferable solution for improving detection across existing detection systems.
