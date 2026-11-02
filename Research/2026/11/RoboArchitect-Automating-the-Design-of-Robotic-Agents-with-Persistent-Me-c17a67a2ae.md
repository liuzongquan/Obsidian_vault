---
title: "RoboArchitect: Automating the Design of Robotic Agents with Persistent Memory"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.42141"
tags: ["RoboArchitect", "机器人智能体", "持久记忆"]
---

# RoboArchitect: Automating the Design of Robotic Agents with Persistent Memory

RoboArchitect让编码模型观察机器人轨迹并迭代改写冻结策略外的执行框架，未见场景成功率从9.7%升至43.3%。

[阅读原文](https://arxiv.org/abs/2610.42141)

## 内容

arXiv:2610.42141v1 Announce Type: cross
Abstract: Recent work shows that a frozen robot policy performs far better inside an agent harness, where control code decides when to query the policy, consult vision tools, or command the arm directly. Yet today these harnesses are built by hand and redesigned for each new robot or benchmark. We show that harness design can be automated, offering a strong alternative to finetuning on a novel setup. In RoboArchitect, a coding model observes a robot's rollouts, diagnoses failures, and iteratively revises the harness around the frozen policy. The harness evolves on a set of episodes for its optimization and is evaluated on held-out scenes and tasks. Without updating any model weights, RoboArchitect raises average success from 9.7% to 43.3% on unseen scenes (4.5x) and from 12.7% to 40.2% on unseen tasks (3.2x), across multiple benchmarks and policies. The gains are largest where the benchmark is far from the policy's training data: wrapping a general-purpose policy, the evolved harness yields a specialist that often outperforms even the finetuned version. Intuitive control strategies are automatically designed, such as lifting a jammed arm clear or reaching in horizontally when an obstacle blocks the way from above. The harness also evolves its own persistent memory, carrying learned experience, such as effective grasp depths, into later decisions. These results suggest that substantial headroom in robotic manipulation lies in the agent harness, and its design can be effectively automated and optimized without weight updates.
