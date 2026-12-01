---
title: "Long-Term Composition of Human-Object Interactions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40241"
tags: ["LT-HOI", "长时HOI", "扩散模型"]
---

# Long-Term Composition of Human-Object Interactions

提出LT-HOI，用扩散模型联合过去与未来上下文生成长时人-物交互序列，并建立ParaHome基准。

[阅读原文](https://arxiv.org/abs/2611.40241)

## 内容

arXiv:2611.40241v1 Announce Type: new
Abstract: Real-world human activities unfold as sequences of temporally dependent human-object interactions (HOIs), yet existing methods address either atomic HOIs in isolation or text-driven motion composition without object or scene context. To bridge this gap, we introduce the task of long-term action composition of HOIs, where a human navigates between and interacts with multiple objects within a 3D scene. The primary challenges lie in producing smooth transitions, scene-aware locomotion, and plausible hand-object interaction. To this end, we propose LT-HOI, a diffusion-based model that jointly conditions on past and future contexts---the past providing kinematic continuity across transitions, the future enabling anticipatory navigation toward upcoming interacting objects. We further integrate Diffusion Noise Optimization for collision avoidance and introduce a hand-object displacement loss to improve contact quality. On the ParaHome dataset, we establish the first benchmark for this task and demonstrate that LT-HOI composes long, temporally coherent HOIs.
