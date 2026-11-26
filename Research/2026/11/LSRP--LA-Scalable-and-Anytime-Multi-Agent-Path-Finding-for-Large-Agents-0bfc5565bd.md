---
title: "LSRP*-LA: Scalable and Anytime Multi-Agent Path Finding for Large Agents with Asynchronous Actions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33793"
tags: ["LSRP*-LA", "多智能体路径规划", "大智能体"]
---

# LSRP*-LA: Scalable and Anytime Multi-Agent Path Finding for Large Agents with Asynchronous Actions

提出LSRP*-LA求解大智能体异步MAPF，可扩展且随时改进解，实验支持最多800智能体，解成本约为近期同步规划器一半。

[阅读原文](https://arxiv.org/abs/2611.33793)

## 内容

arXiv:2611.33793v1 Announce Type: cross
Abstract: Multi-Agent Path Finding (MAPF) seeks collision-free paths for multiple agents from their start locations to their goal locations while minimizing path costs. Most MAPF algorithms assume that each agent occupies a single vertex and that the actions of all agents are synchronized. These assumptions may limit the use of MAPF planners in practice. Existing planners that get rid of both assumptions either handle only a few agents or cannot improve their solutions. Recently, a planner called LSRP\* was proposed, which is scalable and anytime with asynchronous actions, but still limited by that each agent occupies a single vertex. This paper develops a new planner called LSRP\*-LA for MAPF for large agents with asynchronous actions (LA-MAPF-AA), where an agent can occupy several cells. LSRP\*-LA is scalable and complete, and it keeps improving solution quality after the initial solution is obtained until the runtime budget depletes. We analyze the properties of LSRP\*-LA and test it against several baselines with up to 800 agents on various maps. LSRP\*-LA can handle twice as many agents as baseline methods and its solution cost is about half that of recent synchronous planners for large agents.
