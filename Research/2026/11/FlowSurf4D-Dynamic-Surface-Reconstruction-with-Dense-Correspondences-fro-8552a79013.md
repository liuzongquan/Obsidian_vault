---
title: "FlowSurf4D: Dynamic Surface Reconstruction with Dense Correspondences from Multi-View Video"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37461"
tags: ["FlowSurf4D", "动态表面重建", "密集对应"]
---

# FlowSurf4D: Dynamic Surface Reconstruction with Dense Correspondences from Multi-View Video

提出FlowSurf4D，用规范SDF、变形场和双向3D流重建动态表面并建立密集对应。

[阅读原文](https://arxiv.org/abs/2611.37461)

## 内容

arXiv:2611.37461v1 Announce Type: new
Abstract: Reconstructing a deforming surface from multi-view video that is both accurate in every frame and in dense correspondence over time remains an open problem. Existing methods trade one for the other: reconstructing every frame independently gives the most accurate surfaces but no correspondences, template-based methods come with correspondences by design but miss fine details and motions that the template does not capture, dynamic Gaussian methods track primitives that do not lie on a surface, and canonical-deformation methods relate the frames only through deformations into a canonical space that are fit to each frame separately and need not agree. We present FlowSurf4D, which represents a deforming surface by a canonical signed distance field, deformation fields, and bidirectional 3D flow fields between adjacent frames that make the correspondences between frames explicit. The flow fields are supervised by optical flow, regularize the normals of adjacent frames, and are optimized jointly with the surfaces in a sliding window. Chaining the flow fields yields dense correspondences between all frames, more accurate than those obtained through the canonical space of the same model, which enables texture editing and relighting of the reconstructed 4D surfaces. On ActorsHQ and DeformingThings4D, FlowSurf4D reconstructs the most accurate surfaces among dynamic methods on every scene, with the lowest temporal consistency error on DeformingThings4D, and is competitive with per-frame static methods. On DeformingThings4D, its correspondences have a 43% lower mean geodesic error than those provided by the next best dynamic method, whose surfaces are less accurate on every scene, and on real captures they agree best with 2D point tracks in held-out cameras.
