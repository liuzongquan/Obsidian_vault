---
title: "CoworkerBench: Evaluating AI Agents as Coworkers in a Living Organization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36650"
tags: ["CoworkerBench", "组织能力", "智能体评测"]
---

# CoworkerBench: Evaluating AI Agents as Coworkers in a Living Organization

构建CoworkerBench让智能体在模拟组织中工作一天，最佳模型三次全对率仅50%，组织类检查通过率69.7%远低于技术类92.8%。

[阅读原文](https://arxiv.org/abs/2611.36650)

## 内容

arXiv:2611.36650v1 Announce Type: new
Abstract: Much of the difficulty of a job is organizational: it comes from the people around the work, and few agent benchmarks measure it. We introduce CoworkerBench, a new form of evaluation: an AI agent spends a workday as one of the coworkers in a simulated organization, on 100 tasks of everyday work built so that their difficulty is organizational, not technical. Its colleagues are LLM agents with roles, authority and goals of their own, and the environment controls when they act. To pass, the agent must know the limits of its work: what is not its own to decide, promise or share. Reviewers, and 54 professionals who did the same workdays themselves, validated the tasks' realism and fairness. The standard is the people's: asked to grade runs without the tasks' checks, four of five models we evaluate missed more than half of the failed runs. Deployed, an agent has one workday to get right, not the best of three. By that standard, we find that agents are not yet reliable: in three runs, the best solves 84.0% of tasks at least once but only 50.0% every time. They get the work done, but often decide, promise or share what is not theirs to: on average they pass 92.8% of the checks whose difficulty is technical, 69.7% of those whose difficulty is organizational and, among these, 61.3% of those that ask for discretion and fairness. More reasoning cuts failures to act by 30% but failures to hold back by only 10%. And a broad index of general capability, which tracks how a model does on the rest of its checks (r = 0.87), says little about whether it keeps a confidence (r = 0.30); that part of the work may not come with general capability, and must be measured on its own.
