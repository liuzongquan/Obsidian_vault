---
title: "Geo-Force: A Theory of Force Sensing from Object Geometry"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26992"
tags: ["Geo-Force", "虚拟触觉", "力估计"]
---

# Geo-Force: A Theory of Force Sensing from Object Geometry

定义由物体几何计算的虚拟触感力Geometric Force，证明其坐标系旋转、无接触归零与Lipschitz稳定性，并指出几何无法恢复刚度。

[阅读原文](https://arxiv.org/abs/2611.26992)

## 内容

arXiv:2611.26992v1 Announce Type: cross
Abstract: Robots need contact forces to handle delicate objects, but tactile sensors are fragile and hard to integrate, whereas depth sensors, such as RGB-D cameras, are widely available. A virtual touch sensor that keeps the sensing surface of a tactile sensor but replaces its electronics with a touch signal predicted from the target object's geometry, as measured by a depth sensor, could close this gap, yet it is unclear what such a virtual sensor computes and when its output can be trusted. We give a formal answer. We define the Geometric Force as the force on each taxel of a virtual touch sensor, computed in three steps: rendering the surface to be touched as seen from the virtual sensor, predicting the touch signal with a touch map, learned or simulated, and estimating the force from that signal. We prove three properties of the Geometric Force. First, its force vectors only rotate under a change of coordinate frame. Second, it vanishes when the rendered surface does not touch the virtual sensor. Third, it is stable: its error grows at most linearly with the errors of the three steps for Lipschitz maps. The rendering error, in turn, depends on how well the surface is sampled or reconstructed and how accurately the sensor is placed. We then show a fundamental limit: geometry does not reveal the object's stiffness, so no touch map can predict touch exactly for objects of the same shape and different stiffness. Under an elastic contact model, all object-specific knowledge resides in the touch map. From these results, we derive requirements on the depth sensor and the objects, design rules, and the conditions under which such a virtual sensor fails.
