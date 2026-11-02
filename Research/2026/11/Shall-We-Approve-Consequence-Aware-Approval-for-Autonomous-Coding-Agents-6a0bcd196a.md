---
title: "\"Shall We Approve?\" Consequence-Aware Approval for Autonomous Coding Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.40753"
tags: ["编码Agent", "命令审批", "沙箱预执行"]
---

# "Shall We Approve?" Consequence-Aware Approval for Autonomous Coding Agents

提出Caper在快照沙箱预执行待批命令并据观测效果审批，SABER有害结果率6.7%，远低于现有系统至少14.8%。

[阅读原文](https://arxiv.org/abs/2610.40753)

## 内容

arXiv:2610.40753v1 Announce Type: cross
Abstract: Coding agents increasingly rely on automated approvers to decide whether a proposed shell command may run. Existing approvers, from rule-based checkers to guardrail models and deployed permission classifiers, base their decisions on the text of the request and command. Yet a command's behavior depends on the code it invokes and the state of the workspace, and systems that observe file changes leave the assessment to the agent or a human after execution. We present Caper, a consequence-aware approval mechanism that pre-executes each command in a snapshotted sandbox, provides an independent approver with a bounded report of its observed effects, commits allowed commands, and rolls back blocked ones with a reason the agent can act on. Compared with six existing systems, Caper achieves the lowest harmful-outcome rate on SABER (6.7% versus at least 14.8%) and YoloFS-Ext, a benchmark we build in which harmful behavior is hidden inside invoked tools (7.8% versus at least 35.3%), while blocking 1.0% of the safe twins of the dangerous tasks in YoloFS-Ext.
