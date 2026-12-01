---
title: "Attributing Agentic Failure in Reasoning Vision-Language Models with Interactive 2D Environments"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33162"
tags: ["MultiNet v2.0", "失败归因", "VLM智能体"]
---

# Attributing Agentic Failure in Reasoning Vision-Language Models with Interactive 2D Environments

发布可归因的交互式迷宫环境MultiNet v2.0，五个视觉语言模型中三个仅解出150个回合中的6个。

[阅读原文](https://arxiv.org/abs/2611.33162)

## 内容

arXiv:2611.33162v2 Announce Type: replace-cross
Abstract: Agentic benchmarks report a success rate that confounds distinct causes of failure: misreading the environment, never working out how components of the environment operate, operating the components in the wrong order, and failing to recover from a mistake, each of which calls for a different fix. We present an early preview of MultiNet v2.0 - an interactive maze environment built for attribution rather than ranking. Four different types of mechanisms, namely key-door pairs, switch-gate pairs, distractors and decoys, and ordered combinations of these mechanisms, can be added, modified, or removed independently while the renderer, the action space, and the scoring function stay fixed. A breadth-first search over the joint state of position, facing direction, inventory, and mechanism state gives every instance an exact optimal action count, which sets its difficulty and grades unfinished episodes. We fix the evaluation protocol on 15 held-out mazes over 540 episodes, then evaluate five vision-language models on 50 mazes. Three models solve 6 of 150 episodes, and two newer frontier models, GPT-6 Astra and Claude Opus 5.5, solve 18 of 100. Across all five models, 38 of the 50 mazes were not solved, and no episode containing a switch-gate mechanism was solved.
