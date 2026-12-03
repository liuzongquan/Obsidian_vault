---
title: "Short Paper: Rendering the Field, Obeying the Physics: Scene-Aware 3D Gaussian Splatting for Wireless Radiation Fields"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40706"
tags: ["PINN-GS", "无线辐射场", "物理约束"]
---

# Short Paper: Rendering the Field, Obeying the Physics: Scene-Aware 3D Gaussian Splatting for Wireless Radiation Fields

PINN-GS把波传播物理约束融入3DGS渲染，仅在自由空间施加、障碍附近松弛，重建更符合物理。

[阅读原文](https://arxiv.org/abs/2611.40706)

## 内容

arXiv:2611.40706v2 Announce Type: cross
Abstract: Reconstructing wireless radiation fields is a core capability for many sensing and communication systems. Recent neural-field and Gaussian-based representations perform well on this task, but they are mostly data-driven and ignore the physical laws that govern wave propagation. Their predictions can therefore become physically implausible where few measurements are available. Physics-informed neural networks (PINNs) offer a way to address this, yet most existing approaches simply apply equation-based losses to network outputs, treating physics as a generic constraint that is blind to the propagation environment. We argue that effective physical supervision should be scene-aware, enforcing wave-propagation constraints in physically valid free-space regions while relaxing them near obstacles that violate these assumptions. To this end, we present PINN-GS, a 3D Gaussian Splatting (3DGS) framework that integrates physics into the rendering pipeline rather than appending it afterward. Our key idea is to jointly learn the underlying wave field and the propagation structure of the scene directly from measurements, so that physical constraints are applied selectively in free space and relaxed near obstacles, all without explicit geometry or manual scene labels. Experiments on real-world RSSI datasets and a public RFID spectrum benchmark show that PINN-GS consistently outperforms representative neural wireless reconstruction methods, improving reconstruction accuracy and producing more physically consistent field estimates.
