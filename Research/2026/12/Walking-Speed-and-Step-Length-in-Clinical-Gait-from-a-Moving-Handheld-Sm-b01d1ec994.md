---
title: "Walking Speed and Step Length in Clinical Gait from a Moving Handheld Smartphone"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41467"
tags: ["步速测量", "智能手机", "步态"]
---

# Walking Speed and Step Length in Clinical Gait from a Moving Handheld Smartphone

提出手持智能手机视频测量步速与步长的方法，无需标定，步速误差约0.016m/s。

[阅读原文](https://arxiv.org/abs/2611.41467)

## 内容

arXiv:2611.41467v1 Announce Type: new
Abstract: Walking speed is a functional vital sign, yet measuring it requires an instrumented walkway or a timed test on a marked course. A handheld smartphone easily records walking, but measuring speed from one video requires two difficult steps: separating the camera's motion from the person's and recovering metric scale. We combine two feed-forward neural networks, one reconstructing the camera path and scene and one estimating the person's biomechanical pose relative to the camera, with a sequence solver that refines camera, scale and body over the walk. We tune the solver on 25 control participants and compare it with four world-frame human-motion methods against motion capture on 48 held-out participants with neurologic conditions or lower-limb prostheses. Without calibration or the participant's height, our method recovers metric scale to within 2.6% and walking speed to within 0.016 m/s, outperforming naive scale correction and low-pass filtering. This error is well below the minimal clinically important differences for stroke and spinal cord injury (0.15-0.16 m/s) and 69% below the best comparison method. With the recorded height, it falls to 0.012 m/s. Our method also measures step length, stride length and step width with biases within about 1 cm of an instrumented walkway and keeps joint angles within about 6 degrees of motion capture. At two outpatient clinics, its walking speed tracked same-day clinical scores in patients with cervical myelopathy (Spearman rho 0.66).
