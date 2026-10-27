---
title: "Fovea-JEPA: Overcoming Geometric Blind Spots in V-JEPA for Camera Motion Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34033"
tags: ["Fovea-JEPA", "相机运动识别", "几何盲区"]
---

# Fovea-JEPA: Overcoming Geometric Blind Spots in V-JEPA for Camera Motion Recognition

识别V-JEPA的几何盲区，用VGGT作几何专家弱监督并自适应融合，三个基准分别提升9.67/8.67/24.38点。

[阅读原文](https://arxiv.org/abs/2610.34033)

## 内容

arXiv:2610.34033v1 Announce Type: new
Abstract: Camera motion recognition requires separating viewpoint changes caused by camera translation, rotation, or zoom from object motion and scene dynamics. Video-language models often rely on semantic cues and struggle with the geometric evidence needed for this task. Joint-Embedding Predictive Architectures such as V-JEPA offer strong spatio-temporal representations, but our experiments suggest that they underrepresent geometric cues in some regions. Under temporal-reversal supervision, V-JEPA improves overall but degrades on several motion families, whereas a weaker geometry-oriented VGGT predictor improves across all families. We refer to these geometrically underrepresented regions as geometric blind spots and propose Fovea-JEPA to identify and address them. Using V-JEPA as the base model and VGGT as a geometry expert, we construct intervention pseudo-labels from their prediction errors to weakly supervise a blind-spot predictor. The predictor produces token-wise response maps, which are aggregated into a clip-level intervention score to guide adaptive fusion of visual and geometric features. This selective intervention introduces complementary geometric information while preserving reliable visual predictions. Experiments on CameraMotionDataset, CameraBench, and ShotBench demonstrate the effectiveness of Fovea-JEPA, with gains of 9.67, 8.67, and 24.38 percentage points over previously reported state-of-the-art baselines, respectively. Code and models will be released upon acceptance.
