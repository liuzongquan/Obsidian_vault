---
title: "HarnessSQL: Harness-Native Training for SQL Agents in Realistic Database Environments"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12274"
tags: ["HarnessSQL", "Text-to-SQL", "智能体训练"]
---

# HarnessSQL: Harness-Native Training for SQL Agents in Realistic Database Environments

提出HarnessSQL训练框架，在可执行数据库环境中保留完整交互结构做SFT与执行奖励RL，使Qwen3-8B在Spider 2.0-SQLite执行准确率从15.5%升至45.2%。

[阅读原文](https://arxiv.org/abs/2610.12274)

## 内容

arXiv:2610.12274v3 Announce Type: replace
Abstract: Text-to-SQL models are commonly trained to map questions directly to static queries, whereas real-world database agents operate through stateful, multi-turn interaction with live databases -- inspecting schemas, executing probe queries, diagnosing errors, and revising hypotheses. This creates a critical train-deploy mismatch, as the execution harness that mediates this interaction is introduced only at inference time. To bridge this gap, we propose HarnessSQL, a harness-native post-training framework that preserves the full interaction structure throughout both supervised fine-tuning and reinforcement learning. HarnessSQL builds isolated, executable database environments paired with hidden execution oracles, rolls out teachers directly inside the target SQL harness, and retains only verified trajectories for full-sequence SFT, followed by execution-reward RL. Across Spider 2.0-SQLite, HarnessSQL dramatically boosts the execution accuracy of compact models, raising Qwen3-8B from 15.5% to 45.2% and Qwen3-14B from 22.2% to 54.8%, while transferring effectively to out-of-distribution interactive benchmarks such as BIRD-Interact and LiveSQLBench. Our findings demonstrate that training database agents directly within their execution harness is essential for mastering complex, long-horizon database workflows.
