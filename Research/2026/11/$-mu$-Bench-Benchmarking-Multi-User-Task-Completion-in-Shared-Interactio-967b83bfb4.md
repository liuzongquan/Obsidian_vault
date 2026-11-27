---
title: "$\\mu$-Bench: Benchmarking Multi-User Task Completion in Shared Interaction Voice Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34920"
tags: ["μ-Bench", "多用户语音Agent", "联合任务成功率"]
---

# $\mu$-Bench: Benchmarking Multi-User Task Completion in Shared Interaction Voice Agents

提出闭环全双工多用户语音Agent基准μ-Bench，含800个案例，闭源系统联合任务成功率约62%-65%，开源模型低于20%。

[阅读原文](https://arxiv.org/abs/2611.34920)

## 内容

arXiv:2611.34920v1 Announce Type: cross
Abstract: Voice agents in shared spaces must satisfy interdependent multi-user requests while upholding per-user authority, privacy, and task constraints. Existing evaluations offer limited coverage when participants react throughout a session. We introduce $\mu$-Bench, a benchmark for joint task completion in closed-loop, full-duplex multi-user voice interaction. Simulated participants act from isolated profiles of goals, knowledge, and permissions, adapting to the agent's speech and tool outcomes. Across 20 domains, 100 scenarios vary group size, acoustics, and follow-up demands to form 800 cases (408 tool-augmented, 392 tool-free). Joint Task Success (JTS) requires all user goals, privacy boundaries, and terminal states to hold jointly, while Pure JTS further disallows unauthorized tool calls; Attribution, Threading, and Coordination (ATC) diagnostics localize failures. Across 13 voice agents, proprietary systems peak at 62.24\% tool-free and 65.44\% tool-augmented success, while open-weight models remain below 20\%. ATC diagnostics show that open-weight models lag primarily in multi-turn attribution and threading, and controlled contrasts reveal that larger groups consistently degrade joint task success across capable systems. By coupling reactive multi-user simulation with verifiable session-level outcomes, $\mu$-Bench provides a rigorous testbed for shared voice agents.
