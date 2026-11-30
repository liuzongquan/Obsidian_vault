---
title: "Does the Agent's Map Match the Territory? Architectural Claims in AI Agent Context Files and Their Fit with the Code"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29916"
tags: ["CLAUDE.md", "AGENTS.md", "上下文文件"]
---

# Does the Agent's Map Match the Territory? Architectural Claims in AI Agent Context Files and Their Fit with the Code

分析3602个Agent上下文文件，路径声明错误率约2.2%，依赖规则18%写时已破。

[阅读原文](https://arxiv.org/abs/2611.29916)

## 内容

arXiv:2611.29916v1 Announce Type: cross
Abstract: AI coding agents start every session without memory of how a system is built. Developers fill this gap with context files, such as CLAUDE.md and AGENTS.md. Agents treat these files as true, so it matters whether they match the code. We study two kinds of architectural claims that can be checked against a repository: path claims, which name folders and files, and dependency rules, which say what may import what. We check 41,090 path claims and 184 dependency rules from 3,602 context files in 3,346 open-source projects against the code and its history. About 5% of path claims point to paths we cannot find, but we estimate that only 2.2% are real errors, similar to READMEs (3.5%). When code moves, 61% of claims that became stale are fixed, most in the same commit. Dependency rules behave differently: 33 of 184 (18%) were confirmed broken on the day they were written, usually by older code, and nearly all stayed broken. Context files are good maps but less reliable rulebooks: their rules often describe the architecture a team wants, not the one it has. In an exploratory comparison of 7,480 commits, new rule breaks were rare. Agent-assisted commits broke rules about 1.8 times as often as other commits (0.29% vs. 0.16%), but with only 14 breaks this is not significant: an early signal, not evidence of a difference or of its absence. We used an LLM with human review at each step, and discuss what this offers and risks for mining studies.
