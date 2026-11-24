---
title: "From Service Access to Capability Theft: Cloning Task-Solving Capabilities of Proprietary LLM Agents onto Weak Open-Weight Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.07131"
tags: ["CapaTheft", "能力窃取", "智能体安全"]
---

# From Service Access to Capability Theft: Cloning Task-Solving Capabilities of Proprietary LLM Agents onto Weak Open-Weight Agents

提出CapaTheft经工作流抽象与技能改写，将强专有智能体能力克隆到弱开源智能体。

[阅读原文](https://arxiv.org/abs/2609.07131)

## 内容

arXiv:2609.07131v2 Announce Type: replace-cross
Abstract: Proprietary LLM agents provide valuable specialized task-solving capabilities, yet limited service access may expose them to unauthorized capability theft. We investigate a previously underexplored strong-to-weak capability theft threat, where an adversary seeks to reconstruct a stronger proprietary agent's task-solving capabilities on a weaker, attacker-controlled agent. Our motivating study reveals a skill execution gap: even with access to the victim's authentic skills, a weaker agent fails to reproduce its task-solving performance, highlighting the execution asymmetry between stronger and weaker agents. Our key insight is that observable victim executions expose procedural knowledge that, when adapted to the execution capabilities of weaker agents, can enable capability reconstruction. We propose CapaTheft, which reconstructs capability-critical behaviors through workflow abstraction, differential gap diagnosis, and structured skill rewriting, without modifying the weaker agent's model, harness, or tools. Across 20 task scenarios comprising 600 instances and eight victim--attacker configurations, CapaTheft improves task pass rates by over 30% compared with direct skill reuse and recovers over 80% of the victim's capability advantage. Further evaluations demonstrate generalization to unseen instances, cross-system transferability, and the limited effectiveness of existing defenses. Our findings reveal that observable execution information, when adapted to the execution capabilities of weaker agents, can enable strong-to-weak task-solving capability theft without further victim access.
