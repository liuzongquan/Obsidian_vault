---
title: "Scribe3D: Turning VR Sketch Coordinates into Registered and Editable 3D Part Programs without Training or 2D Detours"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39576"
tags: ["Scribe3D", "VR草图", "LLM生成3D"]
---

# Scribe3D: Turning VR Sketch Coordinates into Registered and Editable 3D Part Programs without Training or 2D Detours

提出Scribe3D将VR草图坐标交给LLM写Blender程序，无需训练即生成配准可编辑3D零件，F-score达71.3。

[阅读原文](https://arxiv.org/abs/2611.39576)

## 内容

arXiv:2611.39576v1 Announce Type: new
Abstract: A VR sketch is drawn in 3D and placed where its object should be, yet training-free routes from a VR sketch to a 3D model pass through 2D, rendering the sketch to images and lifting the result back, and lose both depth and placement. We show that a minimal representation suffices instead: written down as coordinates in a normalized metric frame, the strokes let a general-purpose large language model (LLM) write a Blender program that builds the object as named parts in that same frame. The result is registered to the sketch, can be checked against it without ground truth, and can be edited one part at a time. On all 400 hand-drawn sketches of the VRSketch2Shape benchmark, our pipeline, Scribe3D, matches the trained state of the art without training (F-score 71.3 vs. 69.8, p = 0.005; no significant difference in the official Chamfer distance or in aligned F-score; worse in aligned Chamfer distance and normal consistency), and asking the LLM to follow the strokes strictly, a variant we tested after the fact, gives 74.1 vs. 69.5 on the 320 sketches not used to develop it. The representation, more than our prompt or pipeline, carries this: an LL3M-style multi-agent pipeline given the same coordinates reaches a comparable level and two other frontier LLMs reach the trained model's level, whereas line drawings of the strokes instead of the coordinates cost 7.8 points and a 2D detour through an image generator and an image-to-3D model reaches only 43.3. Because output and sketch share a frame, the strokes lie a median 0.54% of the sketch size from the surface without registration, and a 45-degree rotation costs 4.9 points against 25.2 for the trained model. Because the program has named parts, all 499 untouched parts were rebuilt bit-identically across 59 single-part text edits, whereas re-sketching with the trained model ignores the edit or moves the rest of the shape.
