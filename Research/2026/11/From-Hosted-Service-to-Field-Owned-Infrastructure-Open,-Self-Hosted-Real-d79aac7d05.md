---
title: "From Hosted Service to Field-Owned Infrastructure: Open, Self-Hosted Real-Time Camera-Trap Alerting with Regional Open-Weight Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18751"
tags: ["Trap Tracker RT", "相机陷阱", "自托管"]
---

# From Hosted Service to Field-Owned Infrastructure: Open, Self-Hosted Real-Time Camera-Trap Alerting with Regional Open-Weight Models

开源自托管相机陷阱实时告警系统，DeepFaune-SSA物种准确率0.901，上传后约6秒发出告警。

[阅读原文](https://arxiv.org/abs/2611.18751)

## 内容

arXiv:2611.18751v1 Announce Type: new
Abstract: Cellular camera traps can alert field teams within minutes, supporting anti-poaching, threatened-species protection and human-wildlife conflict mitigation. Most systems use central servers, sending images of people and sensitive species locations outside the collecting organisation and often across national borders. We ask whether this capability can run on infrastructure owned by field organisations. Trap Tracker RT is an open-source, self-hosted application that receives images by email or locally via FTP/SFTP, classifies them with a project-specific model and sends alerts through a mail server chosen by the organisation. We evaluated DeepFaune-SSA v1.2, pairing MegaDetector v6 with a DINOv3-based classifier for 33 sub-Saharan taxa, against three open alternatives on 31,131 out-of-distribution images from Kenya, Namibia and Malawi, independent of its training data. DeepFaune-SSA achieved image-level species accuracy of 0.901 (95% CI 0.894-0.908), versus 0.530 for the global SpeciesNet classifier and 0.556 and 0.547 for YOLOv10x and YOLO26x detectors trained on the same regional data. DeepFaune-SSA had the highest recall for all 26 species evaluated. The single-stage detectors missed animals in about a quarter of images; SpeciesNet assigned species labels in only 57%, usually falling back to coarser labels otherwise. In bench tests of the fully local path, alerts were issued about 6 s after upload completion, including with slowed and interrupted uploads. The two-stage pipeline processed 19 images per minute on eight CPU threads without a graphics processor. Trap Tracker RT is used by five organisations in the United Kingdom and Kenya, including for human-elephant conflict mitigation. We discuss how data paths, rather than inference location, determine data sovereignty, the responsibilities of self-hosting and the ethics of real-time monitoring.
