---
title: "From Procedures to Permissions: Learning Precise Subagent Authorization from Agent Skills"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08905"
tags: ["子智能体授权", "Agent Skills", "工具权限"]
---

# From Procedures to Permissions: Learning Precise Subagent Authorization from Agent Skills

提出从Agent Skills合成任务与授权监督，训练子智能体权限授权，ClawArena-Team工具权限精度提升13.4个百分点。

[阅读原文](https://arxiv.org/abs/2611.08905)

## 内容

arXiv:2611.08905v1 Announce Type: new
Abstract: As language agents tackle increasingly complex tasks, they increasingly rely on multiple agents to coordinate specialized work, requiring decisions not only about what each subagent should do but also which tools and workspace resources it should access. Existing agent systems provide mechanisms for controlling tools and execution environments, but do not directly specify the resources required by each delegated subtask. Moreover, task outcomes and execution trajectories alone provide limited supervision for determining whether a subagent has received appropriate permissions. We observe that Agent Skills encode procedural knowledge describing the operations, tools, and files required at each step, providing a natural source of supervision for authorization. Building on this observation, we synthesize tasks and step-by-step procedures from Skills, execute them through subagent delegation in interactive environments, and use verified trajectories to construct training data for task execution and authorization. On ClawArena-Team, our method improves tool permission precision by 13.4 percentage points and workspace permission precision by 24.1 percentage points, while increasing overall task success by 11.6 percentage points for Qwen3.5-35B-A3B. On Terminal-Bench 2.1 and SkillsBench, our method remains competitive with existing agent data synthesis approaches. These results show that the procedural knowledge embedded in Agent Skills provides a source of supervision for precise subagent orchestration that task outcomes alone cannot provide.
