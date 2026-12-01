---
title: "GameSWE: Evaluating Coding Agents in Live Game Runtimes"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39516"
tags: ["GameSWE", "编码Agent", "实时运行评测"]
---

# GameSWE: Evaluating Coding Agents in Live Game Runtimes

发布GameSWE，用150个游戏模组任务在真实运行时评测编码Agent，最强模型解决69.0%。

[阅读原文](https://arxiv.org/abs/2611.39516)

## 内容

arXiv:2611.39516v1 Announce Type: new
Abstract: Coding agents are increasingly evaluated on repository-level tasks, where a change is judged by the repository's own tests. Yet much software runs inside a live host program, where correctness depends on runtime state, lifecycle events, and third-party components loaded alongside it. We introduce GameSWE, a benchmark of 150 repair and construction tasks built from open-source mods for 12 popular games across five programming languages. Each submission is compiled, loaded into the real game or its dedicated server together with the pinned third-party mods it depends on, and judged by fail-to-pass and pass-to-pass tests executed in the live runtime, without mocks or LLM judges. Across seven frontier and open-weight models, the best agent resolves 69.0% of tasks while three models remain at or below 25.0%, and even the best agent's per-game rate ranges from 40.0% to 93.3%. Our analysis shows that 70.0% of unresolved attempts end with the agent submitting its work as complete, and in at least 31.0% the agent reports that its own checks pass, yet the submission fails in the runtime, with failures concentrated at the boundary between code and host: interfaces the ecosystem does not provide, host conventions beyond the code, and logic not connected to the game's lifecycle. GameSWE provides a reproducible testbed for coding agents whose code must work where it runs.
