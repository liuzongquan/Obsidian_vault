---
title: "MatchCityLoc: Aerial Localization in LoD City Models via Surface Normal Matching"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27110"
tags: ["MatchCityLoc", "表面法向匹配", "无人机定位"]
---

# MatchCityLoc: Aerial Localization in LoD City Models via Surface Normal Matching

提出MatchCityLoc，用零样本法向估计与LoD模型渲染法向建立3D-2D对应并求解PnP，实现轻量城市模型下航空定位。

[阅读原文](https://arxiv.org/abs/2610.27110)

## 内容

arXiv:2610.27110v1 Announce Type: new
Abstract: Autonomous Unmanned Aerial Vehicle (UAV) navigation in urban environments requires precise pose estimation. Because Global Navigation Satellite System (GNSS) signals are often unreliable in cities, visual localization serves as a crucial complement. Within this domain, textureless Level-of-Detail (LoD) city models provide a lightweight and privacy-preserving substitute for heavy 3D textured meshes. However, localizing against abstract geometry is challenging. Existing pipelines typically score 2D silhouette overlaps, which can suffer from severe geometric ambiguities. We present MatchCityLoc, a framework that shifts this paradigm to direct feature matching from a noisy 6-DoF pose prior. By extracting surface normals from the query image using a zero-shot foundation model and matching them against rendered LoD normals, we establish explicit 3D-to-2D correspondences. This enables a Perspective-n-Point (PnP) pose solve, which we iteratively refine through a render-and-match loop. Experiments demonstrate strong pose recall and accurate translation and rotation among the evaluated off-the-shelf LoD-based methods with very few renderings. By bridging the modality gap between aerial imagery and texture-free geometry, MatchCityLoc enables accurate localization using lightweight, privacy-preserving city models.
