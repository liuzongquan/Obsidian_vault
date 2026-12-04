---
title: "RadGB: Joint Radar-RGB Driving Video Generation, Rain or Shine"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05501"
tags: ["RadGB", "雷达视频生成", "驾驶仿真"]
---

# RadGB: Joint Radar-RGB Driving Video Generation, Rain or Shine

提出RadGB联合生成相机与雷达驾驶视频，雷达多普勒误差减半，提升恶劣能见度下感知。

[阅读原文](https://arxiv.org/abs/2612.05501)

## 内容

arXiv:2612.05501v1 Announce Type: new
Abstract: Generative simulators for driving produce mostly camera video, leaving out radar, which measures range and radial velocity directly, even in darkness and glare, where cameras degrade. Existing radar generators derive radar from camera or LiDAR data, so a radar scenario can be specified only through that sensor. In poor visibility, the camera carries too little of the scene to specify a safety-critical event such as a truck braking 50 m ahead, and so does the radar derived from it. We present RadGB, to our knowledge the first generative model of joint camera and radar sequences. The user describes a scene with any combination of 3D object boxes over time, ego trajectory, text, and camera frames, and RadGB generates both sensors from it, keeping the radar tied to the scene even when the camera sees little. Building on a pretrained video diffusion model, we find, strikingly, that video pretraining transfers to radar, which the model never saw, halving the Doppler error compared with random initialization. On MAN TruckScenes, a camera-radar detector trained on real data keeps 70% of its real-data mAP on our scenes in poor visibility, versus 29% on scenes from a cascade of existing video and camera-to-radar generators retrained with the same inputs. On nuScenes, with a different vehicle and radar, a camera-radar detector keeps 84% on our scenes, versus 52%. Added to limited real data, our scenes improve fusion detection by 3.6 mAP, and editing the scene description changes both sensors. Together, these results make it practical to train and test radar perception across scenarios and visibilities, specified directly rather than through a camera.
