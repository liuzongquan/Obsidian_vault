---
title: "HELIOS: Hyperbolic Generalized Category Discovery for Remote Sensing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00689"
tags: ["HELIOS", "双曲空间", "遥感分类"]
---

# HELIOS: Hyperbolic Generalized Category Discovery for Remote Sensing

提出HELIOS，首个遥感双曲广义类别发现框架，在三个数据集达SOTA。

[阅读原文](https://arxiv.org/abs/2612.00689)

## 内容

arXiv:2612.00689v1 Announce Type: cross
Abstract: Generalized Category Discovery (GCD) in remote sensing (RS) aims to classify known scene categories while clustering novel ones in partially labelled aerial imagery, where new land-use patterns continually emerge. Existing GCD methods embed features in Euclidean or spherical spaces, whose polynomial volume growth cannot accommodate the deep, exponentially branching hierarchies of RS scenes, causing visually similar categories to crowd together and novel classes to go undiscovered. We introduce HELIOS, the first hyperbolic GCD framework for remote sensing, which embeds features in a Poincar\'e ball whose exponential volume growth mirrors geographic taxonomies. Unlike prior hyperbolic GCD methods that use a single global curvature and treat all pseudo-labels equally, HELIOS introduces three components: (i) depth-adaptive per-level curvatures, learned via a Volume-Matching objective that allocates manifold capacity where the taxonomy branches most densely; (ii) evidential Busemann pseudo-labelling, which gates cluster assignments by Dirichlet uncertainty to suppress confirmation bias from ambiguous aerial categories; and (iii) Busemann ideal prototype anchoring, which assigns categories to distinct ideal boundary directions, guaranteeing angular separation between leaf classes while reserving the low-volume interior for novel classes. On AID, NWPU-RESISC45, and RSSDIVCS, HELIOS achieves state-of-the-art accuracy on both known and novel categories.
