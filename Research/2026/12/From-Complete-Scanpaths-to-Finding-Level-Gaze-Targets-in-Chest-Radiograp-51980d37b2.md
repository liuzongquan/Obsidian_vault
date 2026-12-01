---
title: "From Complete Scanpaths to Finding-Level Gaze Targets in Chest Radiography: Structured Cues and Learned Reweighting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40582"
tags: ["胸片眼动", "注视目标", "REFLACX"]
---

# From Complete Scanpaths to Finding-Level Gaze Targets in Chest Radiography: Structured Cues and Learned Reweighting

将放射科医生完整扫视路径分配为各发现注视目标，比较结构化线索与学习重加权。

[阅读原文](https://arxiv.org/abs/2611.40582)

## 内容

arXiv:2611.40582v1 Announce Type: new
Abstract: Eye tracking records a radiologist's complete scanpath during a reading. A single reading may contain multiple reported findings, so the scanpath does not directly provide a separate gaze target for each finding. We construct these targets by assigning finding-specific weights to the recorded fixations and rendering them as localization maps. Under a shared rendering protocol, we compare a structured baseline that combines anatomical, scanpath, temporal, and directional cues with a learned selector. On 987 REFLACX test instances, the learned selector's pointing-game accuracy was 0.035 higher than that of the structured baseline in the primary instance-weighted comparison (patient-cluster bootstrap 95% confidence interval, 0.007-0.063). Intersection over union (IoU) was similar between methods. Structured cues form a strong baseline, while learned reweighting adds a modest gain in peak localization.
