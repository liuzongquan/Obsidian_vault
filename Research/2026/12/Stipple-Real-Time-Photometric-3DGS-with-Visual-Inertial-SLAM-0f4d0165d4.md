---
title: "Stipple: Real-Time Photometric 3DGS with Visual-Inertial SLAM"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.00931"
tags: ["Stipple", "3DGS", "VI-SLAM"]
---

# Stipple: Real-Time Photometric 3DGS with Visual-Inertial SLAM

Stipple用VI-SLAM关键帧与回环驱动增量3DGS，在线标定暗角与曝光，实时重建PSNR提升7.2dB。

[阅读原文](https://arxiv.org/abs/2608.00931)

## 内容

arXiv:2608.00931v2 Announce Type: replace-cross
Abstract: 3D Gaussian Splatting (3DGS) offers explicit 3D primitives and fast rendering, yet its offline preprocessing and global optimization prevent on-the-fly reconstruction for embodied agents in robotics and XR. These agents already carry VI-SLAM tracking rigs, but existing real-time 3DGS methods ignore tracker signals or assume pinhole, photometrically consistent images, which fisheye lenses, auto-exposure, and vignetting violate. We present Stipple, which drives incremental 3DGS with the keyframes, landmark covisibility, and loop closures of a VI-SLAM system. New views enter through training bursts seeded by dense stereo depth, and we train on raw fisheye images with online vignette and exposure calibration. This sensor-aware optimization alone also improves offline 3DGS training by an average of 3.05 dB PSNR. Stipple improves, on average, over prior real-time methods by 7.20 dB PSNR and, on EuRoC, by 54% in mesh accuracy, and matches or exceeds offline baselines.
