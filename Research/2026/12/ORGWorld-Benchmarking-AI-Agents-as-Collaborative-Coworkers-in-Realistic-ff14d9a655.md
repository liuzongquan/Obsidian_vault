---
title: "ORGWorld: Benchmarking AI Agents as Collaborative Coworkers in Realistic Company Environments"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04464"
tags: ["ORGWorld", "协作同事", "智能体基准"]
---

# ORGWorld: Benchmarking AI Agents as Collaborative Coworkers in Realistic Company Environments

ORGWorld以56个模拟公司环境评测智能体完成全天工作，Claude Fable 5.2解出69.6%工作日。

[阅读原文](https://arxiv.org/abs/2612.04464)

## 内容

arXiv:2612.04464v1 Announce Type: new
Abstract: Can an agent carry out a full day of organizational work correctly without supervision? Such work requires an agent to infer obligations, reprioritize ongoing work as conditions change, and coordinate with colleagues under time constraints. Existing agent benchmarks provide limited evidence of whether agents can reliably fulfill organizational responsibilities under these combined demands. We introduce ORGWorld, a benchmark of 56 simulated company environments, each a full nine-hour workday built around nine business systems, a company handbook, and 15 simulated colleagues. Each workday combines routine operational responsibilities with a cross-department project whose subtasks only colleagues can complete, requiring agents to carry company procedures through dependent steps and maintain progress across responsibilities as new events arrive. We combine expert review and solvability checks with programmatic verification of business outcomes, prohibited actions, and temporal constraints. A workday is solved only when all required responsibilities are completed and no prohibited action occurs. Across 18 frontier models, Claude Fable 5.2 solves 69.6% of workdays and Gemini 4 Carbon solves 55.4%, while 13 models remain below 20%. These results reveal a substantial gap between current frontier agents and the reliability required to carry out organizational work autonomously.
