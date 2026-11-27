---
title: "CompMat-Bench: Benchmarking AI Agents for Computational Materials Science"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.00636"
tags: ["CompMat-Bench", "材料科学", "Agent评测"]
---

# CompMat-Bench: Benchmarking AI Agents for Computational Materials Science

发布94项计算材料学任务的CompMat-Bench，用预先复现的输入输出规则评分，九种LLM单步通过率62.8%-97.9%。

[阅读原文](https://arxiv.org/abs/2610.00636)

## 内容

arXiv:2610.00636v3 Announce Type: replace
Abstract: Evaluating AI agents on scientific research tasks is constrained by the time and resources required for the underlying experiments or calculations. In computational materials research, repeating the same expensive simulations across agents and trials can make evaluation impractical. We introduce CompMat-Bench, a benchmark of 94 tasks derived from recently published computational materials studies, each asking agents to complete a step toward achieving the study's scientific goal. We reproduce the research steps in advance and assess agents on preparing inputs and analyzing outputs for expensive simulations, so expensive simulations can be avoided during evaluation. The reproduced inputs and results serve as ground truth for grading agents with fixed rules, without an LLM judge. We extend the benchmark to four evaluation conditions: single tasks and workflows composed of related tasks, each with full or reduced methodological guidance. In a workflow, the agent runs all simulations itself. With full guidance on single tasks, agents based on nine LLMs demonstrate the ability to complete individual materials research steps, with pass rates of 62.8-97.9% across 94 tasks. Both longer workflows and reduced guidance can limit agent performance, but in different ways for different agents: they lower the pass rates of the weaker agents, whereas the stronger agents fall only when a long workflow is combined with reduced guidance. Failure analysis attributes more failures to scientific errors than to errors in software usage. CompMat-Bench provides a basis for comparing agents on the steps of real materials research and for analyzing agent failure modes.
