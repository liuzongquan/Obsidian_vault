---
title: "Keeping the Agent Out of the Hot Loop: Self-Healing DFT Workflows Across HPC Centers"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34958"
tags: ["LeDFTBuddy", "DFT工作流", "HPC自愈"]
---

# Keeping the Agent Out of the Hot Loop: Self-Healing DFT Workflows Across HPC Centers

提出LeDFTBuddy让LLM智能体只读监控并提案、由确定性控制面执行，在多HPC中心观测1677次错误、恢复731次并完成15次队列迁移。

[阅读原文](https://arxiv.org/abs/2611.34958)

## 内容

arXiv:2611.34958v1 Announce Type: new
Abstract: High-throughput Density Functional Theory (DFT) workflows are widely used in computational chemistry, materials science, and condensed matter physics, but large-scale runs still require substantial human intervention when calculations, workflow daemons, queues, or archival steps fail. LLM agents can help reduce this supervision, but our deployment experience shows that giving them direct control to launch, cancel, or modify jobs risks wasting expensive compute or human debugging time. Motivated by this, we introduce LeDFTBuddy, an agentic monitoring and build workflow that helps construct a deterministic self-healing control plane while keeping LLM agents outside the production hot path. LeDFTBuddy observes the workflow state through typed read-only tools, diagnoses unresolved incidents, writes issues and draft PRs, and routes proposed fixes through adversarial review and human approval before deployment. The multi-agent workflow helped build and harden a deterministic outer loop for common DFT workflow failures and provide a queue migration policy across computational infrastructure for stalled jobs. Across multiple hardware partitions and HPC centers, the outer loop observed 1,677 remote workflow errors, recovered 731 of them with deployed logic, backfilled 8,343 missing records, and ran 15 queue migrations without duplicate live executions. The main lesson is that agents are useful for finding missing policies, but state-changing recovery for large-scale scientific workflows should remain deterministic or human-approved.
