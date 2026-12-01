---
title: "STRATA: Symmetry-Aware Physics-Manifold Discovery and Submodular Pareto Labeling on Unlabeled Circuit Graphs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39313"
tags: ["STRATA", "电路图", "物理验证"]
---

# STRATA: Symmetry-Aware Physics-Manifold Discovery and Submodular Pareto Labeling on Unlabeled Circuit Graphs

提出STRATA无监督电路图框架，结合拓扑规范化、物理流形识别与Pareto标签，在多个CMOS工艺上提升分类并产出验证拓扑。

[阅读原文](https://arxiv.org/abs/2611.39313)

## 内容

arXiv:2611.39313v1 Announce Type: cross
Abstract: Learning generative and predictive models on circuit graphs requires datasets pairing topologies with verified trade-off manifolds, yet public analog corpora provide only unlabeled, defect-prone netlists. Existing unsupervised pipelines suffer verification-blind corpus collapse: syntax and polarity ambiguities break differential equilibrium, symmetry-blind per-device sizing fails on multi-stage graphs, and $\max(\mathbf{Z},\mathbf{0})$ clipping masks deficits inside $K$-means centroids. We present STRATA, an unsupervised physics-verified framework that canonicalizes circuit graphs, identifies classes across ten analog families, and distills each feasible graph into a Pareto trade-off card with SKY130 multi-corner amplifier certification. Canonical Topology and Port Recovery (CTPR) heals orientation defects via Laplacian potentials, extracts 1-WL symmetry orbits, and checks polarity and servoed common-mode observability in one solve, enabling Physics-Manifold Circuit Identification (PMCI) to pair zero-SPICE pruning with orbit-level $g\_m/I\_D$ lookup sizing. Pareto-Hypervolume Trade-Off Atlas (PHTA) combines strict Pareto filtering, a bi-Lipschitz homeomorphism for deficit fallback, and $(1-1/e)$-optimal submodular hypervolume selection. Across 4,084 graphs and 665,017 ngspice-42 evaluations on 130nm/45nm/28nm CMOS, STRATA lifts SPICE-verified 11-class Macro-F1 by 4.66x-6.14x on matched 28nm (4.82x on SKY130), cuts false-frontier medoids to 0.00% (vs. 13.75%) while lifting $k=1$ Precision@1 to 40.0% (vs. 18.3%), and yields 824 verified topologies (1,103 multi-PDK cards) speeding OpAmp sizing by 1.31x over cold-start ($p\_{\mathrm{Holm}}=0.0126$).
