---
title: "HyperDrone: Simulation-to-Reality Transfer at Millions of Frames per Second"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28950"
tags: ["HyperDrone", "光追渲染", "仿真到真机"]
---

# HyperDrone: Simulation-to-Reality Transfer at Millions of Frames per Second

提出超快四旋翼仿真器HyperDrone与HyperLux光追引擎，批量渲染比现有方案快20倍，并成功实现真机迁移。

[阅读原文](https://arxiv.org/abs/2610.28950)

## 内容

arXiv:2610.28950v1 Announce Type: cross
Abstract: We present HyperDrone, an extremely fast quadrotor simulator focused on high-performance batch rendering that is more than 20x faster than existing state-of-the-art batch quadrotor simulators. HyperDrone combines highly optimized multirotor dynamics with HyperLux, a new ray-tracing engine that supports Nvidia OptiX, Vulkan, Apple Metal and WebGPU backends that takes full advantage of modern ray-tracing hardware, capable of running both components entirely on the GPU. HyperLux renders RGB, depth, semantic/instance segmentation, surface normals and optical flow observations at configurable levels of fidelity, including reflections, realistic lighting, motion blur, anti-aliasing, and Physically Based Rendering (PBR). Even in the highest-fidelity settings, HyperLux achieves millions of Frames Per Second (FPS) on consumer-grade GPUs while rendering realistic 3D scenes. We demonstrate the merits of HyperDrone by training a vision-based yaw-control policy purely in simulation and transferring it to a real small-scale quadrotor (Crazyflie) with a camera, running completely onboard.
