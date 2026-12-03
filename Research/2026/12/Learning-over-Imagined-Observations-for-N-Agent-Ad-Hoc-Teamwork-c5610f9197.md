---
title: "Learning over Imagined Observations for N-Agent Ad Hoc Teamwork"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03884"
tags: ["LION", "世界模型", "Ad Hoc团队"]
---

# Learning over Imagined Observations for N-Agent Ad Hoc Teamwork

LION用多Agent世界模型在想象轨迹上优化策略，SMAC上环境步数比POAM少52至123倍。

[阅读原文](https://arxiv.org/abs/2612.03884)

## 内容

arXiv:2612.03884v1 Announce Type: new
Abstract: N-agent ad hoc teamwork (NAHT) requires a controlled subteam of agents to cooperate with uncontrolled teammates whose behaviors are unknown in advance. Existing solutions are model-free and must experience many team compositions directly in the environment, which makes learning sample inefficient. We propose LION (Learning on Imagined Observations for N-agent Ad hoc teamwork), which brings model-based reinforcement learning to NAHT: a multi-agent world model is learned from the controlled agents' own interaction, and the controlled agents' policies are optimized on trajectories imagined with that model. Because the uncontrolled teammates are part of the dynamics the model must predict, teammate behavior is considered even without an explicit agent-modeling module or teammate labels. On the StarCraft Multi-Agent Challenge, LION reaches within 400k environment steps the return that the model-free POAM baseline attains only after about 13M, needing between 52 and 123 times fewer environment steps across performance levels, and its return is unchanged when deployed with teammates it never trained with. A linear probe of the frozen world model shows that the teammates' type becomes decodable from its latent state within the first steps of an episode, without any teammate label in training. Our results indicate that world models are a practical route to sample-efficient NAHT.
