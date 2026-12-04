---
title: "PhotonJEPA: Self-Supervised Learning in Low Light with Single-Photon Cameras"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04983"
tags: ["PhotonJEPA", "单光子相机", "自监督"]
---

# PhotonJEPA: Self-Supervised Learning in Low Light with Single-Photon Cameras

PhotonJEPA自监督适配V-JEPA直接处理单光子二值测量，低光活动识别与检测优于先重建再识别基线。

[阅读原文](https://arxiv.org/abs/2612.04983)

## 内容

arXiv:2612.04983v1 Announce Type: new
Abstract: Single-photon cameras record binary photon detections rather than image intensities. In extremely low light, individual frames contain little recognizable structure. Existing methods typically reconstruct intensity images before applying vision models, but reconstruction becomes unreliable when photons are scarce and objects move. We instead ask: can a video foundation model learn to perceive directly from sparse photon measurements? We introduce PhotonJEPA, a self-supervised adaptation of V-JEPA for single-photon cameras. A photon adapter learns to convert binary measurements into spatiotemporal tokens, while a masked student learns to predict features from a teacher observing an independent, higher-flux photon realization, without reconstruction or task labels. These features support activity recognition, detection, and tracking through lightweight supervised probes. Across simulated and real low-light data, PhotonJEPA outperforms baselines on activity recognition and detection, and is competitive on tracking. Analysis reveals that PhotonJEPA encodes correspondences over time. Our results demonstrate that pretrained video representations can transfer to sparse photon measurements, offering an alternative to reconstruct-first low-light perception.
