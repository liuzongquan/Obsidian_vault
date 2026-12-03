---
title: "Grokking as a Subspace Search: Computing the Destination Before Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30116"
tags: ["grokking", "子空间搜索", "泛化"]
---

# Grokking as a Subspace Search: Computing the Destination Before Training

证明群任务上grokking是对目标子空间的搜索，限定该子空间后150步即泛化，远快于64050步。

[阅读原文](https://arxiv.org/abs/2611.30116)

## 内容

arXiv:2611.30116v2 Announce Type: replace-cross
Abstract: Grokking is the phenomenon in which a neural network generalizes long after it has memorized its training data, and no explanation of the delay has determined before training where the network is heading. We show that on group tasks this destination can be computed from the task itself. The symmetry of the task fixes one family of candidate subspaces, and two requirements of the task select from it the subspace that we call the target subspace. This lets us test the hypothesis that the delay is a search for the target subspace, and that the progress of this search sets when the network generalizes. Restricted to the target subspace, the network generalizes in $150$ steps instead of $64{,}050$, before it has even fit its training set. With the target subspace ablated, it stops at an accuracy ceiling that we compute before training and that no trained network exceeds. In vanilla training, the network moves toward the target subspace during the delay, and moving it there during training brings generalization earlier. On every group task that we tested, grokking is a search for the target subspace, and the delay is the time that this search takes.
