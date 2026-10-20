---
title: "InJePA: Intention-First Latent Planning with Coupled JEPA World Models for Visual Navigation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23896"
tags: ["InJePA", "JEPA", "视觉导航"]
---

# InJePA: Intention-First Latent Planning with Coupled JEPA World Models for Visual Navigation

InJepa以潜在意图为中心，用双JEPA闭环耦合意图、动作与后果，提升视觉导航规划。

[阅读原文](https://arxiv.org/abs/2610.23896)

## 内容

arXiv:2610.23896v1 Announce Type: cross
Abstract: Visual navigation requires goal directed planning informed by predictions of environment dynamics. Representative navigation world model methods propose complete action candidates before predicting consequences for selection or search updates. For each candidate, predictions primarily evaluate proposed actions rather than guide its stepwise construction. To this end, we propose InJepa, an intention first planning paradigm centered on latent states. A goal conditioned JEPA proposes latent intentions, and an action conditioned JEPA continually predicts future latent states. Both operate in a shared latent space to align their predictive representations. Within each candidate, predicted consequences feed into the next intention proposal and action inference, forming a closed loop of intention, action, and consequence. This extends the world model's role beyond evaluation to leading candidate construction through latent intentions. We evaluate InJepa through closed loop image goal navigation in Habitat MP3D. The results show effective multistep navigation through intention guided action generation and consequence feedback. Experiments across encoders further support applicability across visual representations. These findings support latent intentions as the central planning object and show that world models can directly guide plan construction through coordinated reasoning about intentions and consequences. Code is available at https://github.com/zhuxun132/InJepa.
