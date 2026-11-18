---
title: "Coordination of Heterogeneous Teams with Uncertain Task Requirements"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21828"
tags: ["多智能体", "图神经网络", "任务发现"]
---

# Coordination of Heterogeneous Teams with Uncertain Task Requirements

提出基于CAAT图的层次化规划器，联合协调异构团队的任务发现与执行，并可零样本迁移到室内场景。

[阅读原文](https://arxiv.org/abs/2611.21828)

## 内容

arXiv:2611.21828v1 Announce Type: cross
Abstract: Coordinating a team of heterogeneous agents to complete tasks with unknown requirements is a challenging multi-agent planning problem. Agents differ in their ability to discover task requirements and in their ability to engage tasks, so the planner must coordinate task discovery, execution, and staging. This paper introduces a hierarchical planner that uses a graph neural network policy to assign actions to agents, then finds a path to the action's location using a shortest-path algorithm. The central part of our approach is the CAAT graph, which is a graph representation of the planning context consisting of the agents, tasks, capabilities, and actions. We demonstrate that our learned planner can jointly coordinate a heterogeneous team to simultaneously discover task requirements and complete tasks in a shorter time compared to baselines that optimize task discovery and task engagement independently. Furthermore, we show that our policy can zero-shot plan on out-of-distribution settings by training only on an outdoor map then transferring without finetuning to an indoor map with more agents, tasks, and capabilities than seen during training.
