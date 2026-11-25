---
title: "Field Life: Particle Life as Interacting Chemical Fields"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32844"
tags: ["Field Life", "元胞自动机", "粒子生命"]
---

# Field Life: Particle Life as Interacting Chemical Fields

提出Field Life元胞自动机，将颜色视为化学场通道，通过环形卷积与交互矩阵生成运动结构并发布120个规则。

[阅读原文](https://arxiv.org/abs/2611.32844)

## 内容

arXiv:2611.32844v1 Announce Type: cross
Abstract: Field Life is a cellular automaton inspired by the interaction dynamics of Particle Life. In Particle Life, each particle has a colour, and an interaction matrix sets how strongly each colour attracts or repels each other colour. In Field Life, each colour is a channel of the automaton, and each cell holds a concentration of every colour. One step of the rule has three parts. Each colour is convolved with a ring-shaped kernel, which measures how much of that colour surrounds a cell. The interaction matrix combines these measurements into an attraction for each colour. The mass of each colour then moves toward higher attraction, in a way that conserves mass. A random matrix and a random initial state are usually enough to produce moving structure: bodies that glide, bodies that shed diffuse clouds, and gliders that break up into smaller gliders. We sample rules at random, keep the rules that move and form structure, and describe the patterns that appear: colours that sort into regions, colours that form stripes, and gliders, compact bodies that travel across the grid. The simulation and 120 saved rules, which we call worlds, are released.
