---
title: "A Morphological Approach to Inverse Lithography"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32742"
tags: ["MorphILT", "逆光刻", "可制造掩模"]
---

# A Morphological Approach to Inverse Lithography

提出MorphILT形态学逆光刻方法，用可微评分函数生成满足制造约束的掩模。

[阅读原文](https://arxiv.org/abs/2611.32742)

## 内容

arXiv:2611.32742v1 Announce Type: new
Abstract: Lithography is a critical step in the manufacturing of chips that works by projecting light through a patterned mask and subsequently focusing it onto a photosensitive layer on top of a wafer. The task of finding a mask that prints a desired pattern on the wafer is called inverse lithography technology (ILT). The design of the mask is complicated by the fact that it must satisfy a set of constraints in order to be manufacturable. In this paper we provide a mathematical characterization of these constraints. Next, we develop a scoring function that allows us to measure whether a given mask satisfies the manufacturing constraints and if not, how badly the constraints are violated. Since our scoring function is (sub-)differentiable it can be used as the regularizer in a gradient-based inverse problem solver. We show that the resulting MorphILT algorithm that we developed can generate manufacturable masks that have nearly the same print quality as the (unmanufacturable) masks obtained from unconstrained inverse lithography.
