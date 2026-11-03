---
title: "An Axiomatic Framework for Reinforcement Learning in Open Multi-Agent Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03301"
tags: ["Shapley值", "开放多智能体", "IPPO"]
---

# An Axiomatic Framework for Reinforcement Learning in Open Multi-Agent Systems

论文基于Shapley公理为开放多智能体强化学习建立公理化框架，提出Shapley/Banzhaf Machines模板，在NAHT基准提升IPPO与POAM的学习效率与泛化。

[阅读原文](https://arxiv.org/abs/2611.03301)

## 内容

arXiv:2611.03301v1 Announce Type: cross
Abstract: Open multi-agent systems, where only a subset of agents are controllable, are central to real-world domains such as smart grids, yet lack a principled foundation for reinforcement learning algorithm design. We study this setting through n-agent ad hoc teamwork (NAHT), a recent framework for learning in open multi-agent environments. We propose an axiomatic framework that derives value function learning from the Shapley axioms (Efficiency, Symmetry and Linearity), treating them as structural constraints rather than heuristic design choices. This formulation builds on a novel NAHT decomposition, which characterises the fundamental difference between open and fully controllable multi-agent systems, and establishes a cooperative game-theoretic foundation for learning. We further show that enforcing these axioms on learning individual value functions recovers the Shapley value for Dec-POMDPs, providing a principled bridge between reinforcement learning and classical cooperative game theory. Building on this framework, we introduce Shapley Machines and Banzhaf Machines, two generic algorithmic templates that can be instantiated with standard reinforcement learning methods. When applied to strong base algorithms such as IPPO and POAM, our methods consistently improve learning efficiency and generalisation to unseen agent types and conventions across NAHT benchmark tasks. The code of experiments is published on https://github.com/hsvgbkhgbv/axiomatic-rl-naht.
