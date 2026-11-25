---
title: "Rethinking Geometric Depth in Monocular 3D Object Detection: A Projection-Consistent Reformulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11607"
tags: ["MonoPCA", "单目3D检测", "前表面偏差"]
---

# Rethinking Geometric Depth in Monocular 3D Object Detection: A Projection-Consistent Reformulation

指出深度几何公式的前表面偏差，提出投影一致重表述PCDepth与GeoAlign，KITTI AP3D提升1.44%。

[阅读原文](https://arxiv.org/abs/2611.11607)

## 内容

arXiv:2611.11607v2 Announce Type: replace
Abstract: Monocular 3D detection (Mono3D) hinges on recovering depth from a single image, for which the geometric formulation $z \approx f \cdot H / h\_{2D}$ is widely adopted due to its simplicity and direct grounding in projective geometry. We show that this formulation harbors a systematic, projection-induced bias: substituting the 2D bounding-box height $h\_{2D}$ recovers the depth of an object's visible front surface rather than its center, causing size-dependent underestimation that persists even under ground-truth inputs. We address this front-surface bias with MonoPCA, a unified framework built on a projection-consistent reformulation. At its core, PCDepth retains the measurable $h\_{2D}$ and closes the gap to center depth through an orientation- and size-aware correction derived from perspective geometry, eliminating the bias without introducing ill-posed regression targets. Because PCDepth couples depth to predicted object size and orientation, attribute perception becomes essential. We therefore introduce GeoAlign, a teacher-student framework that transfers geometric representations from Vision Foundation Models into a lightweight student, strengthening attribute perception at no inference cost. Across four challenging benchmarks, MonoPCA achieves SoTA performance, including a +1.44% AP$\_{3D}$ gain on the KITTI leaderboard and +2.80% on Omni3D$\_{OUT}$. Code is available at https://github.com/alanzhangcs/MonoPCA.
