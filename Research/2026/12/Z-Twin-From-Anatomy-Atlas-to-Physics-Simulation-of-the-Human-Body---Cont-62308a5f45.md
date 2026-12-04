---
title: "Z-Twin: From Anatomy Atlas to Physics Simulation of the Human Body - Contracting Soft-Tissue Muscles Produce Functional Movement"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05768"
tags: ["Z-Twin", "人体数字孪生", "FEM仿真"]
---

# Z-Twin: From Anatomy Atlas to Physics Simulation of the Human Body - Contracting Soft-Tissue Muscles Produce Functional Movement

提出解剖优先Z-Twin，用有限元与Hill肌肉驱动双腿数字孪生实现肌肉驱动行走。

[阅读原文](https://arxiv.org/abs/2612.05768)

## 内容

arXiv:2612.05768v1 Announce Type: new
Abstract: Human digital twins require models in which anatomical structures relate to physical function. We propose an anatomy-first approach that starts from an open anatomical atlas (Z-Anatomy) and progressively gives its structures mechanical function. As a proof of concept, we implement a GPU-accelerated, volumetric, physics-based finite element (FEM) model of both lower limbs. Hill-type muscle forces act as fibre-direction stress in its soft-tissue elements and reach the bones through them, so that force transmission and muscle deformation are coupled. The model is driven either kinematically, with prescribed joint motion, or by its muscles, activated by a reinforcement-learning policy trained on a fast simplified version of the model and applied unchanged to the volumetric body. In kinematic walking the tissue mesh stays intact (at most 3 inverted elements per muscle, attachment gaps <= 1.4 mm). In muscle-driven walking, the volumetric model walks 4.9 m in 7 s without falling at 111 steps/min (reference 109), tracking hip, knee and ankle within 8.5, 8.6 and 9.0 deg RMSE. Simulation takes 4.6-16 min per simulated second on one GPU. This work demonstrates the feasibility of an anatomy-first concept for digital twins, a first step towards anchoring physics-based models from different fields of human physiology to the same anatomical structures, so that they can be combined into one harmonised, modular digital twin.
