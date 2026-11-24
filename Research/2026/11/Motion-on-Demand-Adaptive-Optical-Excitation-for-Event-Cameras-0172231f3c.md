---
title: "Motion on Demand: Adaptive Optical Excitation for Event Cameras"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30641"
tags: ["EvGaze", "事件相机", "自适应光学"]
---

# Motion on Demand: Adaptive Optical Excitation for Event Cameras

提出EvGaze事件相机系统，用多模态控制器自适应调节棱镜转速，减少冗余事件并保留边缘。

[阅读原文](https://arxiv.org/abs/2611.30641)

## 内容

arXiv:2611.30641v1 Announce Type: new
Abstract: Event cameras respond only to brightness changes, so whether an edge is visible depends on image motion perpendicular to it---a motion that constantly shifts with camera and scene dynamics. Rotating a wedge prism in front of the lens introduces controlled image motion to reveal static or slow edges. However, a fixed rotation speed cannot adapt to changing motion conditions: when natural motion is already sufficient, additional optical excitation generates redundant events and introduces unnecessary alignment errors. Inspired by the division of labor between fast haltere feedforward and slower visual feedback in fly gaze control, we present EvGaze, an event camera system that adaptively regulates prism rotation speed. EvGaze employs a learned multimodal controller that integrates luminance, event, and inertial observations, with a fast inertial pathway that refines speed decisions between visual updates. To preserve geometric consistency during speed changes, we compensate for prism-induced image motion at individual event timestamps using measured encoder angles. On EvMotion, EvGaze recovers more edges than full-speed prism rotation with 39% fewer events. On DSEC with simulated optical modulation, it reaches 0.73 feature-tracking success (compared with 0.55 on native events and 0.67 at 180 RPM) while generating 26% fewer events than 360 RPM. Real-device experiments further demonstrate online closed-loop adaptation, reducing average event rates by 17% relative to full-speed rotation.
