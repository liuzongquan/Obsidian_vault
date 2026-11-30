---
title: "GameAtlas: Bringing LLM Agents Back to Basics in Visual Coding and Spatial Reasoning for Game Development"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36351"
tags: ["GameAtlas", "游戏开发", "视觉编码"]
---

# GameAtlas: Bringing LLM Agents Back to Basics in Visual Coding and Spatial Reasoning for Game Development

论文推出GameAtlas，把游戏开发拆成91个可独立验证任务且无需LLM裁判，GPT-6-Astra终评69.10分但仍难满足精细视觉空间约束。

[阅读原文](https://arxiv.org/abs/2611.36351)

## 内容

arXiv:2611.36351v1 Announce Type: new
Abstract: Games are a compelling showcase for frontier coding agents. The result is immediately visible and playable, while building a complete game demands long-horizon visual coding and spatial reasoning. Existing game-generation benchmarks often focus on end-to-end performance. In a finished game, the effects of many interdependent decisions are difficult to disentangle, making it hard to measure individual capabilities consistently and objectively or pinpoint where an agent falls short. One-shot generation is also a poor proxy for professional production, where the value of a deliverable depends on whether it can be refined and used in the next stage. The distinct stages of professional game development offer a natural framework for assessing these capabilities individually. We introduce GameAtlas, a benchmark that breaks down eight stages of professional game development into 91 independently verifiable tasks. Each task requires an agent to satisfy specific visual or spatial constraints through code. Game development experts translate these constraints into executable criteria that score the submitted artifacts directly, without an LLM judge. Agents can inspect their artifacts, revise their code, and resubmit to hidden tests within each task's submission budget. This design lets us measure both the accuracy of an agent's initial implementation and its ability to correct errors using feedback. We evaluate 17 models on GameAtlas. GPT-6-Astra achieves the highest final score, improving from 55.95 on its first submission to 69.10 out of 100 on its last. Even with repeated opportunities to test and refine their work, frontier coding agents still struggle to satisfy the precise visual and spatial constraints of professional tasks.
