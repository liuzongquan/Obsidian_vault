---
title: "From Single-Actor Environments to Multi-Actor Event Worlds: Can LLMs Be Event World Models?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30488"
tags: ["事件世界模型", "多主体预测", "Diplomacy"]
---

# From Single-Actor Environments to Multi-Actor Event Worlds: Can LLMs Be Event World Models?

基于外交游戏与Polymarket构建基准，检验LLM能否作为事件世界模型预测他方行为。

[阅读原文](https://arxiv.org/abs/2610.30488)

## 内容

arXiv:2610.30488v1 Announce Type: new
Abstract: World models help agents assess the consequences of their actions before acting. Many real systems, however, involve multiple actors who make their own decisions, can evolve even when the agent takes no action, and are only partially observed through event logs. We formalize these systems as event worlds and ask whether large language models can predict future observations from the log and the agent's proposed actions. We build complementary benchmarks from human Diplomacy games and real Polymarket trades. Our hierarchical framework compares prediction with and without other actors' actions, then tests multi-step rollouts, predictions for actions never taken, and usefulness to agents. Fine-tuning and more data improve prediction when all actors' recorded actions are given. With only the agent's action, models struggle when other actors strongly affect the outcome, and larger models and longer histories help little. This gap also limits multi-step prediction and agent decisions, with models overestimating plan success. Yet imagined experience and initialization from world models can still improve policy learning. Anticipating other actors' actions remains a central challenge for event world modeling.
