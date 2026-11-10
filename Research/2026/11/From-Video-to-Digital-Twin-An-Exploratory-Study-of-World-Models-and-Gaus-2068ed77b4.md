---
title: "From Video to Digital Twin: An Exploratory Study of World Models and Gaussian Splatting on In-the-Wild Video"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10013"
tags: ["世界模型", "高斯泼溅", "数字孪生"]
---

# From Video to Digital Twin: An Exploratory Study of World Models and Gaussian Splatting on In-the-Wild Video

探索用商业世界模型和3D高斯泼溅从公开仓库参观视频构建数字孪生，20帧生成约74.7万splat，局部写实但离开拍摄路径迅速退化。

[阅读原文](https://arxiv.org/abs/2611.10013)

## 内容

arXiv:2611.10013v1 Announce Type: new
Abstract: Generative world models and 3D Gaussian Splatting promise to turn ordinary video into explorable 3D scenes, but little is reported on how they behave on uncurated, in-the-wild footage. We study what these models recover when the only input is a publicly available news walkthrough of a food bank warehouse, with presenters walking through every shot and no drawings, scans or site visit, and we use the result as the geometry of a digital twin. A commercial world model given 20 frames recovered camera poses and metric depth for three areas, which we fused into about 747,000 Gaussian splats for 200 credits (20 US cents). Splat models optimized locally on a CPU, at no credit cost, were photorealistic near the filmed path but degraded quickly away from it. On held-out frames, scored in pixels not covered by people, they reached 21.2 and 23.1 dB PSNR from 64 and 43 training frames, and lost 3.8 and 5.4 dB when given only the 8 frames a world model accepts. Removing the trainer's background fill and person-hull carving raised held-out PSNR, showing that cleaning the space behind moving people costs fidelity in observed pixels while its gain lies where no ground truth exists. Asking the world model to generate views of areas the video never showed failed on the provider's side twice, so extrapolation could not be evaluated and unseen space was filled by a scripted model instead. We also describe the corrections needed to turn world-model output into a valid, metric Universal Scene Description (OpenUSD) asset with its native splat schema, which serves as the only interface to a data layer, a browser viewer, Blender and NVIDIA Omniverse. The findings suggest that today's models recover the observed parts of a real scene cheaply and at metric scale, while few-view fidelity and extrapolating unobserved space remain open. The work is an exploration of these methods, not a deployed product.
