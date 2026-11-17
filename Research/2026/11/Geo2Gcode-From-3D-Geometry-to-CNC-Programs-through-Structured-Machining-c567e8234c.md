---
title: "Geo2Gcode: From 3D Geometry to CNC Programs through Structured Machining Primitives"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20092"
tags: ["Geo2Gcode", "CNC编程", "加工基元"]
---

# Geo2Gcode: From 3D Geometry to CNC Programs through Structured Machining Primitives

Geo2Gcode通过结构化加工基元与确定性编译器，将3D网格直接转换为CNC粗加工G代码。

[阅读原文](https://arxiv.org/abs/2611.20092)

## 内容

arXiv:2611.20092v1 Announce Type: new
Abstract: Turning a 3D shape into a Computer Numerical Control (CNC) program is still largely manual. For every part, a machinist chooses setups, tools, step-downs, and toolpath patterns. We present Geo2Gcode, which converts a target mesh directly into standard G-code through structured machining primitives. Each primitive couples an indexed machining direction, a closed per-view reconstruction of the target, and explicit tool-radius, layer-height, and clearing-pattern parameters, and compiles deterministically into layerwise toolpaths via signed-distance queries. Most of the fidelity comes from this compiler. A lightweight selector trained with a voxel stock simulator fills in primitive parameters without per-part manual settings, approaching the finest fixed setting at about a quarter of its toolpath length. In simulation on ABC parts, Geo2Gcode reaches roughing fidelity comparable to an expert-tuned commercial CAM setup with a moderately longer toolpath, and clearly improves on a default CAM configuration. Generated programs run in a commercial G-code simulator, and one part is machined on a physical CNC mill. These results demonstrate that roughing programs can be generated directly from geometry without per-part CAM tuning.
