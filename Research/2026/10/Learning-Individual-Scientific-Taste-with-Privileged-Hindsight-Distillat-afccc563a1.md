---
title: "Learning Individual Scientific Taste with Privileged Hindsight Distillation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19719"
tags: ["科学品味", "后见蒸馏", "个性化"]
---

# Learning Individual Scientific Taste with Privileged Hindsight Distillation

把科研品味建模为准则评估到偏好的个体映射，用特权后见蒸馏冷启动，15 次比较即可捕捉个体差异。

[阅读原文](https://arxiv.org/abs/2610.19719)

## 内容

arXiv:2610.19719v1 Announce Type: new
Abstract: Scientific taste shapes which research directions researchers pursue, and it varies across individuals. Existing work evaluates research directions along multiple evaluation criteria or models scientific taste using community feedback signals such as citations and reviews, but neither directly captures how individuals translate assessments under the same criteria into different preferences. We model scientific taste as a researcher-specific mapping from criterion-level assessments in a shared, evidence-grounded evaluation space with proposal-visible evidence, to relative preferences. A population-level mapping learned from retrospective supervision provides a cold start when individual feedback is scarce. We introduce Privileged Hindsight Distillation (PHD), which uses later-emerging scientific evidence during training to improve proposal-time criterion assessment and the population mapping, while exposing only proposal-visible information at inference. We evaluate our approach primarily in quantum research, where structured public reviews are largely unavailable, and use pairwise proposal comparison as a direct interface for observing individual taste. With only 15 comparisons per researcher, our method captures sharply different tastes, including opposing preferences over the same research-direction pairs when they trade off across evaluation criteria. In an interactive study, personalized rankings also surface proposals associated with greater subsequent user engagement, connecting learned taste to downstream research exploration.
