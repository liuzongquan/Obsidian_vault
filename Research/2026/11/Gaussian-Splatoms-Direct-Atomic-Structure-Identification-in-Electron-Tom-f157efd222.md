---
title: "Gaussian Splatoms: Direct Atomic Structure Identification in Electron Tomography"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23444"
tags: ["Gaussian Splatoms", "原子电子断层", "高斯泼溅"]
---

# Gaussian Splatoms: Direct Atomic Structure Identification in Electron Tomography

提出Gaussian Splatoms以原子为中心参数化电子断层重建，每个原子为可学习3D高斯，在仿真和2.3万原子纳米颗粒上更稳健。

[阅读原文](https://arxiv.org/abs/2611.23444)

## 内容

arXiv:2611.23444v1 Announce Type: cross
Abstract: Atomic electron tomography (AET) computationally reconstructs the 3D atomic structure of materials from a series of 2D projection measurements acquired at different tilt angles. Inspired by Gaussian splatting techniques from computer vision, we introduce an atom-centric parameterization for modeling AET samples. Instead of a conventional volumetric representation with a grid of voxels, we model the sample as a list of atoms, where each atom is a 3D Gaussian characterized by learned location, scale, and amplitude. The Gaussian model is a natural fit for atoms that allows us to easily incorporate prior information grounded in physics; we impose isotropy of atoms, a minimum interatomic distance, and realistic atomic radii. We show in simulation that our method is more robust than volumetric baselines to real-world imaging challenges, including a limited number of measurements and low electron dose. We further show that our method yields a more physically plausible reconstruction of an experimental 23,000 atom iron-platinum nanoparticle than a previously published volumetric reconstruction. Beyond tomography, our representation is a promising tool for any atomic resolution imaging modality (e.g. multislice electron ptychography).
