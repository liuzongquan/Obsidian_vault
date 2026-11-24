---
title: "GeLiFiSH: Recursive LiDAR Keypoint Estimation with Ground and Moving Object Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30402"
tags: ["GeLiFiSH", "LiDAR关键点", "地面分割"]
---

# GeLiFiSH: Recursive LiDAR Keypoint Estimation with Ground and Moving Object Segmentation

提出GeLiFiSH无学习LiDAR关键点滤波，结合地面与运动目标分割，提升跨会话关键点重复性。

[阅读原文](https://arxiv.org/abs/2611.30402)

## 内容

arXiv:2611.30402v1 Announce Type: new
Abstract: LiDAR registration and loop closure often rely on sparse keypoints, which must remain repeatable across sessions, viewpoints, and sensors. To handle differing scan patterns, detectors typically operate on accumulated submaps, which introduces latency and processes each submap independently, so repeated observations are never fused. Height-based detectors also reference structure to an estimated ground, so its inconsistency across sessions propagates into the keypoints. Moreover, dynamic objects leave ghost trails that can be mistaken for static structure. We present GeLiFiSH (Geometric LiDAR Filtering with Sequential Hypothesis testing), a learning-free filter that recursively estimates persistent keypoints at scan rate. A height-structure detector runs on a rolling voxel map, and detections initialize tracks with a position, covariance, and existence probability, accepted or rejected by a sequential probability ratio test. Ground segmentation provides a sensor-agnostic height reference, and moving object segmentation removes dynamic points before map insertion. On SemanticKITTI, HeLiMOS, and HeLiPR, spanning five LiDARs and multiple sessions, GeLiFiSH attains the highest average keypoint repeatability among the compared detectors and the second-highest cross-session registration recall from keypoints alone, behind ISS which extracts four times as many keypoints. With one parameter set and no sensor-height prior, both ground and moving object segmentation modules outperform their baselines on average.
