---
title: "HaNDF: Object-Conditioned Geometric Neural Hand Distance Fields"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08578"
tags: ["HaNDF", "手物交互", "神经距离场"]
---

# HaNDF: Object-Conditioned Geometric Neural Hand Distance Fields

提出物体条件神经距离场HaNDF建模合理手部关节姿态，可用于姿态细化、遮挡重建与物理合理操作合成。

[阅读原文](https://arxiv.org/abs/2611.08578)

## 内容

arXiv:2611.08578v1 Announce Type: cross
Abstract: We propose, HaNDF, object-conditional neural distance fields as data-driven priors for modeling the plausible hand-object configurations, in the product manifold of hand articulations. While recent unconditional generative priors showed success in modeling human pose, hands are versatile articulated bodies often found in interaction with other objects. This makes it crucial to develop a generative prior which can model the plausible hand poses conditioned on the object under interaction. To this end, our HaNDF proposes a geometry-aware, object-conditioned neural distance field, representing the plausible articulations in the zero-level set of a conditional field. We leverage tools from Riemannian geometry to (i) represent plausible hands in the zero level-set of an object-induced neural field, and (ii) project a given pose onto this field. Using HaNDF, we can also optimize for a plausible condition, determining the object under interaction. Our extensive evaluations demonstrate that our HaNDF provides a flexible and powerful prior for hand-object interaction, suitable for applications such as pose refinement, reconstruction under occlusion, and physically plausible manipulation synthesis.
