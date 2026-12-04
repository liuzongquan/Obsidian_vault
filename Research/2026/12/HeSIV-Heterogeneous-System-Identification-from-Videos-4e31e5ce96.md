---
title: "HeSIV: Heterogeneous System Identification from Videos"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.06279"
tags: ["HeSIV", "视觉系统辨识", "材质场拟合"]
---

# HeSIV: Heterogeneous System Identification from Videos

提出HeSIV在冻结的预训练本构模型下为每个粒子拟合一个编码，无需材质类别标签，构建HeSIV-Bench并在14条轨迹上优于适配版OmniPhysGS。

[阅读原文](https://arxiv.org/abs/2612.06279)

## 内容

arXiv:2612.06279v1 Announce Type: new
Abstract: Visual system identification fits a physical model to motion observed in video, but real scenes contain spatially varying materials, while learned constitutive models are fitted with one set of weights or one code per scene or object. HeSIV instead fits one code per particle under one frozen pretrained constitutive model, through a differentiable Material Point Method, from a start screened among 32 pretrained codes, without assigning a material family to any region. We introduce HeSIV-Bench, a synthetic multiview benchmark of seven scenes with spatially varying materials, each in two variants, for 14 trajectories. One frozen model and one fitting recipe fit all 14, across five material families, to an observed Chamfer distance of 0.073-0.280 x 10^3 mm^2, below an adapted OmniPhysGS on all 14. Without any family label, the fitted fields are below MOSIV, which is given each object's family, in observed and future error on seven of the fourteen trajectories, and the per-particle fit has a lower future error than both one-code fields, the screened start and a shared fit, on 13 of 14. On PAC-NeRF, without its family annotation, HeSIV has the lowest mean Chamfer distance.
