---
title: "BRICE: Brain-inspired Recurrent Illusory Contour Encoder for Point Cloud Completion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23001"
tags: ["BRICE", "点云补全", "预测编码"]
---

# BRICE: Brain-inspired Recurrent Illusory Contour Encoder for Point Cloud Completion

受大脑错觉轮廓机制启发设计可插拔循环编码器BRICE，在MVP2K等点云补全基线上带来提升。

[阅读原文](https://arxiv.org/abs/2610.23001)

## 内容

arXiv:2610.23001v1 Announce Type: new
Abstract: Mainstream point cloud completion methods are unanimously based on deep learning architectures. On one hand, these methods tend to repetitively stacking attention modules to enhance network performance, which drifts away from the neat design of unified and interpret-able networks; on the other hand, nearly all existing architectures rely solely on feed-forward connections to propagate information, neglecting feedback from deeper layers. The recurrent neural architecture, formed by feedforward-feedback loops, have shown its ability to generate Illusory Contours (ICs) in the V1 brain region of mammals; and ICs are essentially a completion mechanism of the brain for visual information. Motivated by this, we design a Brain-inspired Recurrent Illusory Contour Encoder (BRICE) to "imagine" what is missing in the incomplete 3D point clouds. Building upon the foundation model of Predictive Coding (PC), the plug-and-play nature enables BRICE to be seamlessly integrated into mainstream point cloud completion baselines. Experimental results show that BRICE can enhance various completion baselines on different 3D datasets such as MVP2K, PCN, and PlantPCom. Our code: Https://github.com/wangyunlei-wyl/BRICE.
