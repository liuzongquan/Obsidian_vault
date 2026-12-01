---
title: "Flow4RT: Seeing Motion through Geometry"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40995"
tags: ["Flow4RT", "4D重建", "点图"]
---

# Flow4RT: Seeing Motion through Geometry

提出Flow4RT，以位移几何统一多视角点图预测，联合恢复相机、重建与3D跟踪。

[阅读原文](https://arxiv.org/abs/2611.40995)

## 内容

arXiv:2611.40995v1 Announce Type: new
Abstract: Most feedforward models for dynamic scenes follow VGGT's multi-head design: a dedicated head regresses camera poses, while separate decoders predict motion or tracks. For image pairs, Flow4R offered a geometric alternative: predicting local and displaced 3D point maps with a rigidity map recovers camera pose, reconstruction, and tracking from one closed-form alignment. We present Flow4RT, which extends this formulation to joint multi-view inference by seeing motion as displaced geometry. Both outputs reduce to the same primitive -- a 3D point map with a per-pixel weight, denoting confidence for local geometry and rigidity for displaced geometry. A single shared dense head therefore decodes both: local geometry is predicted once per view with context from all input views, and relative motion for any requested pair. Rigidity-weighted alignment recovers camera motion, reconstruction, and 3D tracks without a pose head, and lets the rigid reference be changed at inference by reweighting the alignment. On WorldTrack, Flow4RT achieves the highest average tracking APD and ties for the highest reconstruction APD, ranking in the top two on both metrics for both tasks. These results indicate that 4D reconstruction and tracking emerge from one ability: tracing 3D points across views.
