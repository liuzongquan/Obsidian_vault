---
title: "OmniEgoCap: Device-Agnostic Sequence-Level Egocentric Motion Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2512.19283"
tags: ["OmniEgoCap", "第一视角", "运动重建"]
---

# OmniEgoCap: Device-Agnostic Sequence-Level Egocentric Motion Reconstruction

OmniEgoCap用序列级扩散与几何感知可见性增强，实现跨设备第一视角全身运动重建。

[阅读原文](https://arxiv.org/abs/2512.19283)

## 内容

arXiv:2512.19283v3 Announce Type: replace
Abstract: Commercial egocentric devices capture human behavior in everyday settings, yet full-body motion reconstruction must generalize across diverse cameras and mountings. This is challenging because head trajectories under-determine body motion, while hand observations are intermittent and camera-dependent: a hand may disappear simply because it has left the camera's field of view. Existing methods treat such absences as missing data, relying on fixed visibility regimes or post-hoc optimization, and fail to generalize across devices. We present OmniEgoCap, a sequence-level diffusion framework for device-agnostic egocentric full-body motion reconstruction. Our key insight is that egocentric videos contain sequence-level evidence about both the wearer and the camera-induced visibility structure, enabling OmniEgoCap to infer consistent body shape and coherent motion from sparse head and hand cues. To prevent overfitting to a single camera setup, we further introduce geometry-aware visibility augmentation, which synthesizes visibility patterns from realistic variations in camera geometry. We also present OmniEgoDB, the first mocap benchmark that pairs ground-truth motion with recordings from multiple consumer egocentric devices. Experiments on synthetic, real-device, and in-the-wild settings demonstrate superior motion reconstruction, robust cross-device generalization, and coherent in-the-wild results.
