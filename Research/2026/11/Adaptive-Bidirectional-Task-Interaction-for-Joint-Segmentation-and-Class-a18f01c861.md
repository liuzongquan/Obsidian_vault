---
title: "Adaptive Bidirectional Task Interaction for Joint Segmentation and Classification of Breast Ultrasound"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.01295"
tags: ["乳腺超声", "多任务分割", "IoU 72.9%"]
---

# Adaptive Bidirectional Task Interaction for Joint Segmentation and Classification of Breast Ultrasound

提出任务交互模块与自适应交互加权，乳腺超声分割分类在BUSI达72.9%、BUSI-WHU达85.4%平均IoU。

[阅读原文](https://arxiv.org/abs/2603.01295)

## 内容

arXiv:2603.01295v3 Announce Type: replace-cross
Abstract: Lesion segmentation and classification in breast ultrasound inform each other, yet many multi-task networks couple the two tasks only through shared features. This paper introduces a decoder in which a Task Interaction Module (TIM) exchanges latent features between the segmentation and classification branches at each of four levels, and an Adaptive Interaction Weighting (AIW) unit uses activation dispersion to set, per image and level, one softmax budget that the two directions share. Multi-scale context fusion (MSCF) adds dilated context to the residual blocks. On BUSI and BUSI-WHU, split so that duplicate images and, for BUSI-WHU, images of one patient stay within one partition, the model exceeds the mean IoU of CNN, transformer, multi-task and same-backbone baselines, reaching 72.9% and 85.4%, and flags lesion pixels in 19.0% of its predictions on normal BUSI test images against 33.3% for MTI-Net. Replacing the per-image budget by fixed or learned constant coefficients, or by independent sigmoid gates, costs 0.92 to 1.51 IoU points on BUSI. Code and data partitions: https://github.com/C-loud-Nine/Adaptive-Task-Interaction-BUS
