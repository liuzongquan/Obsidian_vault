---
title: "NFTBench: LLM Agents on Executable NFT Tasks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35667"
tags: ["NFTBench", "LLM智能体", "合约状态"]
---

# NFTBench: LLM Agents on Executable NFT Tasks

构建NFTBench，含510个可执行NFT任务，评估15个LLM智能体的意图对齐能力。

[阅读原文](https://arxiv.org/abs/2611.35667)

## 内容

arXiv:2611.35667v1 Announce Type: cross
Abstract: Non-fungible tokens (NFTs) originally represented asset ownership under ERC-721. Subsequent standards introduce programmable rights, such as time-limited usage and control over associated assets. These extensions make NFT instructions state-dependent, requiring LLM agents to reason about contract states and signing permissions. However, existing blockchain agent benchmarks primarily evaluate transaction execution, leaving such decision-making underexplored.
We introduce NFTBench, a benchmark of 510 executable NFT tasks derived from NFT standards and deployed contract implementations. It evaluates whether agents correctly execute requests, recognize infeasibility, or seek clarification. We construct state-counterfactual task pairs to evaluate agent decisions under varying states with identical user instructions. A rule-based grader verifies the entire execution trajectory without an LLM judge.
Our evaluation of 15 LLMs reveals a gap between transaction competence and intent alignment. Agents struggle to resolve user intent under varying NFT states (1--42 of 45 state pairs solved on both sides), particularly when clarification is needed (10 of 15 models achieve at most 30% success on synthetic clarification tasks). Even correct ending decisions can conceal execution violations (63 failures missed by final-state grading).
