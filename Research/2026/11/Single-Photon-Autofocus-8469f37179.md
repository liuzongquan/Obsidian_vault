---
title: "Single-Photon Autofocus"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36144"
tags: ["单光子对焦", "SPAD", "泊松统计"]
---

# Single-Photon Autofocus

研究单光子二值图像自动对焦，解释低光下对比度曲线反转并验证SPAD相机5毫秒对焦。

[阅读原文](https://arxiv.org/abs/2611.36144)

## 内容

arXiv:2611.36144v1 Announce Type: new
Abstract: This work introduces and demonstrates a framework for autofocus with single-photon, binary images. In combination with a highly sensitive single-photon avalanche diode (SPAD) camera, our approach successfully focuses on objects moving upwards of 700k pixels per second in normal office lighting conditions. As light levels decrease towards darkness, our approach remains fast, allowing autofocus in 5 ms in lighting equivalent to a full moon's illumination.
Our theory is based on a curious observation---on single-photon frames, conventional contrast metrics often produce inverted focus curves. That is, metrics which are normally maximized when the image is in focus are instead minimized. By considering the Poisson statistics of photon arrival, we explain this behavior and derive when this inversion occurs for the commonly used pixel variance focus metric; show that, as a result of pile-up, simply averaging the photon count serves as an effective SPAD focus metric; and validate the predictions with in-lab experiments.
