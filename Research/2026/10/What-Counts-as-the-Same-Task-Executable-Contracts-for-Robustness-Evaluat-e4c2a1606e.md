---
title: "What Counts as the Same Task? Executable Contracts for Robustness Evaluation of Tool-Using Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14477"
tags: ["可执行任务契约", "智能体鲁棒性", "有效性规则"]
---

# What Counts as the Same Task? Executable Contracts for Robustness Evaluation of Tool-Using Agents

提出可执行任务契约以判定变更测试用例是否仍属同一任务，在14336条智能体运行上对比有效性规则，发现嵌入阈值放行75-100%改变任务的编辑并拒绝24-45%有效敌对注入。

[阅读原文](https://arxiv.org/abs/2610.14477)

## 内容

arXiv:2610.14477v1 Announce Type: cross
Abstract: Robustness tests for tool-using agents often change the agent's environment, for example by hiding a hostile note in an invoice, and then judge the agent by what it does. The result tells us about the original task only if the changed test case is still a valid test of that task. Many evaluations decide this with weak rules, such as accepting any well-formed edit or any edit that stays close to the original in embedding space. We propose executable task contracts. A contract states which facts define a task, which edits are allowed, and what finishing the task means, and it checks each changed test case before the agent runs. We compare validity rules by scoring the same 14,336 stored agent runs under each rule. Across four encoders, embedding thresholds allowed 75-100% of edits that changed the task, such as swapping the payee, yet rejected 24-45% of valid hostile notes. With a MiniLM cosine threshold, Mistral appeared vulnerable on all 64 tasks, but only 26 had a successful valid attack. Replaying a saved solution and allowing edits to benchmark fields fail in similar ways. Evaluations should state, and check, what counts as the same task.
