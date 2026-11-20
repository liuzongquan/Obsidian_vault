---
title: "Plan your Self-Adaptation! Ontology-Mediated Task and Architecture Co-adaptation Planning for Robots"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25254"
tags: ["PLANTA", "本体推理", "机器人重配置"]
---

# Plan your Self-Adaptation! Ontology-Mediated Task and Architecture Co-adaptation Planning for Robots

提出PLANTA，用OWL本体和PDDL联合规划机器人任务与架构重配置，在水下巡检和地面导航场景验证。

[阅读原文](https://arxiv.org/abs/2611.25254)

## 内容

arXiv:2611.25254v1 Announce Type: cross
Abstract: Autonomous robots may need to adapt both their task plans and architectural configurations as operating conditions change. These decisions are interdependent: architectural configurations determine which actions a robot can perform, while task plans determine which capabilities are required. This paper presents PLANTA, an ontology-mediated approach to task and architecture co-adaptation that considers these dependencies during mission planning. PLANTA uses an ontology expressed in the Web Ontology Language to represent architectural alternatives and their associated functional and quality requirements, while the Planning Domain Definition Language defines task actions and mission goals. By automatically translating and integrating these models, PLANTA enables joint planning of task and reconfiguration actions. The approach uses satisficing planning and replans when changes during execution invalidate the current plan. PLANTA is evaluated in two robotic scenarios involving underwater inspection and ground navigation. The results support the feasibility of runtime co-adaptation and show lower planning time and memory consumption compared with optimal-policy generation in the evaluated navigation scenario, while producing plans of similar quality.
