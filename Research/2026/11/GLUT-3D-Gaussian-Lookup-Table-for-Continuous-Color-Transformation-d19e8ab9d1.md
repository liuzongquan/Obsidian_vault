---
title: "GLUT: 3D Gaussian Lookup Table for Continuous Color Transformation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.19889"
tags: ["GLUT", "3D高斯LUT", "颜色变换"]
---

# GLUT: 3D Gaussian Lookup Table for Continuous Color Transformation

提出GLUT，用可学习3D高斯基元连续表示颜色变换，并扩展CGLUT预测多LUT参数；精度与效率优于神经LUT并表示局部编辑。

[阅读原文](https://arxiv.org/abs/2605.19889)

## 内容

arXiv:2605.19889v2 Announce Type: replace-cross
Abstract: 3D Lookup Tables (3D LUTs) are widely used for color mapping, but their grid-based representation discretizes the RGB space, leading to a capacity-memory trade-off that becomes prohibitive when storing large numbers of LUTs. Recent approaches use implicit neural representations to improve scalability, but their black-box nature limits interpretability and localized editing. In this paper, we propose Gaussian LUT (GLUT), a continuous and explicit representation of color transformations using learnable 3D Gaussian primitives. By eliminating fixed-resolution grids, GLUT provides flexible representational capacity with a compact memory footprint. Its spatially localized primitives also facilitate interpretation and targeted editing. Building on GLUT, we introduce Conditional Gaussian LUT (CGLUT), a compact generator that predicts GLUT parameters for multiple LUTs within a shared framework, enabling smooth blending between color styles. GLUT further supports efficient local editing by allowing targeted adjustments to specific color regions without retraining the model. Experiments show that GLUT outperforms existing neural LUT representations in both accuracy and efficiency, while supporting controllable localized color editing. CGLUT further improves compact modeling and smooth blending of multiple color styles. Code is available at https://github.com/CVC-Color/glut.
