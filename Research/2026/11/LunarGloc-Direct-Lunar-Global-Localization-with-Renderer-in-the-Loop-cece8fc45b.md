---
title: "LunarGloc: Direct Lunar Global Localization with Renderer in the Loop"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36614"
tags: ["LunarGloc", "月球定位", "渲染闭环"]
---

# LunarGloc: Direct Lunar Global Localization with Renderer in the Loop

LunarGloc用物理精确月球渲染器与基础模型做直接全局定位，通过蒙特卡洛搜索确定航天器位姿。

[阅读原文](https://arxiv.org/abs/2611.36614)

## 内容

arXiv:2611.36614v1 Announce Type: new
Abstract: Remote sensing of the Moon's surface from orbit is vital to further our understanding of its composition and support future exploration. Advanced remote sensors however require highly accurate positioning of the Moon-orbiting spacecraft that radar tracking from Earth is unable provide due to the distances involved. Vision-based navigation has emerged as a compelling approach to achieve lunar global localization. However, existing approaches rely on detecting and matching natural landmarks on the surface such as craters, which are impractical over landmark-poor regions and brittle due to the need to accurately detect and segment the observed landmarks. In this paper, we propose a direct lunar global localization method that employs all pixel information in the query image to determine the pose of the spacecraft. Central to our method is using a physically accurate lunar rendering engine and a pretrained foundation model to overcome the sim-to-real gap to achieve robust matching across diverse lunar terrains. An efficient Monte Carlo algorithm that conducts global search with the renderer in the loop is developed to precisely localize the query image. Results on a novel real lunar image dataset indicates the accuracy and computational efficiency of our method.
