---
title: "CineEvolve: An Agentic Self-Evolution Framework for Cinematic Multi-Shot Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29590"
tags: ["CineEvolve", "多镜头生成", "E-GRPO"]
---

# CineEvolve: An Agentic Self-Evolution Framework for Cinematic Multi-Shot Video Generation

提出导演-评论家合一的智能体自演化框架CineEvolve及E-GRPO训练，用于电影级多镜头视频生成。

[阅读原文](https://arxiv.org/abs/2610.29590)

## 内容

arXiv:2610.29590v1 Announce Type: new
Abstract: Cinematic multi-shot video generation requires both narrative planning and iterative refinement. Existing methods either lack narrative reasoning or rely on feed-forward workflows without policy updates. In this paper, we propose CineEvolve, an agentic self-evolution framework for cinematic multi-shot video generation that unifies a Director and a Critic within a single vision-language policy. Emulating real-world filmmaking that couples iterative direction with critical feedback, we train CineEvolve via alternating reinforcement learning, where the Director surfaces flaws to sharpen the Critic, and the updated Critic guides the Director's targeted revisions. To stabilize co-evolution, we introduce Evolutionary GRPO (E-GRPO), leveraging historical anchoring and revision safeguarding to mitigate advantage inflation. Additionally, we contribute CineTraj, a 40K cinematic trajectory dataset spanning creation, critique, and revision. Extensive experiments demonstrate that CineEvolve outperforms existing approaches. Our code will be available at https://github.com/JingZhe-8/CineEvolve.
