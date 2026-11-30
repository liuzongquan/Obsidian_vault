---
title: "Mundo: Towards Customizable World Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37932"
tags: ["Mundo", "世界模型", "场景程序"]
---

# Mundo: Towards Customizable World Models

提出可定制世界模型Mundo，用视觉语言智能体恢复可编辑场景程序并执行物理仿真，优于现有3D代理重建方法。

[阅读原文](https://arxiv.org/abs/2611.37932)

## 内容

arXiv:2611.37932v1 Announce Type: new
Abstract: World models simulate how environments evolve under actions and physical conditions. Existing video models capture rich appearance and motion priors, but implicit scene states limit direct control over the objects and physical properties that determine an interaction. We present Mundo, a customizable world model that represents objects and their physical properties in an editable, executable scene program. Given context views of a scene, a vision-language agent recovers the object layout and refines it through automatic visual verification and numerical fitting. The program separates spatial layout and physical properties from appearance, allowing a coarse geometric proxy to support interaction while the images retain scene detail. Executing the program computes motion and contact under specified actions, forces, and physical settings. The resulting states are rendered as proxy frames that guide a video model, with the context views providing appearance references. Mundo supports spatial exploration and controllable physical simulation, while outperforming existing methods in 3D proxy reconstruction and camera-controlled video generation.
