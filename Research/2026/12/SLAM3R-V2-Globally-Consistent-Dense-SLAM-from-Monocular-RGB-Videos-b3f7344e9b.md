---
title: "SLAM3R-V2: Globally Consistent Dense SLAM from Monocular RGB Videos"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05911"
tags: ["SLAM3R-V2", "稠密SLAM", "全局闭环"]
---

# SLAM3R-V2: Globally Consistent Dense SLAM from Monocular RGB Videos

提出SLAM3R-V2加入G2C模块，实现单目RGB视频前馈式全局一致稠密SLAM。

[阅读原文](https://arxiv.org/abs/2612.05911)

## 内容

arXiv:2612.05911v1 Announce Type: new
Abstract: While feed-forward dense SLAM systems excel at local reconstruction, they can suffer from accumulated drift over extended trajectories due to the lack of global loop closure. To address this, we introduce SLAM3R-V2, an upgraded version of SLAM3R that achieves globally consistent dense SLAM from monocular RGB videos in a purely feed-forward manner. Our core contribution is a Global-to-Closure (G2C) module, which corrects potential drift upon revisiting through a hierarchical refinement mechanism that balances global geometric consistency with computational efficiency. Alongside G2C, SLAM3R-V2 incorporates minimal yet necessary upgrades to SLAM3R's Image-to-Points (I2P) and Local-to-World (L2W) modules to support fast anchor initialization as well as online tracking and mapping. Implemented on a unified transformer backbone with module-specific adaptations, the entire pipeline seamlessly couples local reconstruction with global refinement. Experiments across diverse datasets show that SLAM3R-V2 outperforms existing dense SLAM methods in both camera tracking accuracy and scene reconstruction quality. Code: https://github.com/PKU-VCL-3DV/SLAM3R-V2.
