---
title: "Sat3D-Bench: Benchmarking Large-Scale 3D Scene Generation from a Single Satellite Image"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37929"
tags: ["Sat3D-Bench", "卫星图像", "3D场景生成"]
---

# Sat3D-Bench: Benchmarking Large-Scale 3D Scene Generation from a Single Satellite Image

发布Sat3D-Bench，含550对卫星图像与三维城市场景，用11项指标评测22种单图3D生成方法。

[阅读原文](https://arxiv.org/abs/2611.37929)

## 内容

arXiv:2611.37929v1 Announce Type: cross
Abstract: Generating a large-scale 3D urban scene from a single satellite image requires preserving scene-wide layout, surface appearance, and relative vertical structure. Visual plausibility alone does not establish fidelity to the corresponding environment, motivating evaluation against paired 3D references. We introduce Sat3D-Bench, a benchmark comprising 550 high-quality pairs of satellite images and textured 3D urban scenes curated from approximately 56K candidate 3D scenes. The selected scenes span 29 cities across five continents, with scene extents ranging from 100 to 1,000 m. Predictions and references are independently normalized and evaluated using fixed-view renderings, complete mesh surfaces, and relative-elevation maps. Eleven metrics are organized into appearance quality and geometry fidelity, covering visual quality, reference appearance agreement, surface distance, matching and coverage, input--shape alignment, and relative elevation. We systematically evaluate 22 generation methods to characterize their ability to recover large-scale urban scenes in terms of appearance, surface completeness, and relative vertical structure. Sat3D-Bench establishes a common foundation for method comparison and capability diagnosis, supporting research on single-image 3D generation for complex urban environments. Project page: \href{https://geox-research.github.io/Sat3D-Bench/}{Sat3D-Bench}.
