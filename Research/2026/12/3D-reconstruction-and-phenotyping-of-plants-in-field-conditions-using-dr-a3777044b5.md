---
title: "3D reconstruction and phenotyping of plants in field conditions using drone-based and 360-degree panoramic imaging"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 64
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02831"
tags: ["植物表型", "3DGS重建", "无人机成像"]
---

# 3D reconstruction and phenotyping of plants in field conditions using drone-based and 360-degree panoramic imaging

论文比较手持、无人机与360度相机三种平台及四种神经重建方法在田间大豆绿豆表型测量中的几何一致性与性状稳定性。

[阅读原文](https://arxiv.org/abs/2612.02831)

## 内容

arXiv:2612.02831v1 Announce Type: new
Abstract: Neural 3D reconstruction methods are usually compared by the quality of their rendered images rather than by the quality of the reconstructed geometry, from which plant traits are measured. Plant studies of neural reconstruction have also mostly been conducted indoors. We therefore compared the reconstructed geometry and canopy traits of field-grown soybean and mungbean plants across three imaging platforms and four neural reconstruction methods. The plants were imaged at three different time-points using a handheld smartphone, a drone, and a 360-degree camera on a ground robot, and were reconstructed using Nerfacto, Instant-NGP, 3D Gaussian Splatting (3DGS), and 2D Gaussian Splatting (2DGS). We used the close-range handheld reconstructions as a reference for the geometry of the drone and 360-degree reconstructions. We also measured the canopy height and projected canopy area of individual plants from the reconstructions. Rendered image quality was a poor indicator of geometric agreement and trait stability. The drone 3DGS reconstructions had high image quality but contained floating geometry above the canopy which affected trait measurements, whereas the Nerfacto reconstructions agreed best with the handheld reference despite their low image quality. The 360-degree robot gave canopy areas close to those from the drone, but not reliable heights. This study shows that neural reconstruction methods for plant phenotyping should therefore be compared by geometric agreement and trait reliability along with rendered image quality. Overall, we found that 2DGS combined high image quality with stable trait measurements, and that drone imaging with 2DGS or Nerfacto is a practical platform for measuring plant traits in the field.
