---
title: "When Tool Calls Succeed but Workflows Fail: Anomalies at the Agent-Tool Boundary"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.15397"
tags: ["MCP", "Agent工具边界", "事务语义"]
---

# When Tool Calls Succeed but Workflows Fail: Anomalies at the Agent-Tool Boundary

提出外部效应历史模型与八类异常目录，并统计MCP注册表98291个工具的注解覆盖情况。

[阅读原文](https://arxiv.org/abs/2609.15397)

## 内容

arXiv:2609.15397v2 Announce Type: replace
Abstract: AI agents increasingly execute long-running workflows that externalize effects through independently supplied tools. Under retries, speculative execution, concurrency, and partial failures, the resulting external state may be inconsistent with the workflow's intended resolution: required effects may be missing or duplicated, aborted effects may survive, and committed effects may depend on provisional state that is later withdrawn. Advanced transaction models address related failures, but assume that lower-level operations expose the semantics they depend on: whether an effect occurred, whether it can be compensated, staged, or safely reordered. Shared agent-tool interfaces usually do not. We contribute an effect-history model that separates events in the external world from the runtime's observations of them, and a catalog of eight recurring external-effect anomalies. From the catalog we derive the boundary capabilities required to exclude each anomaly in general, and four points where black-box tool invocation alone cannot provide a general guarantee. We then ask how much of this is expressible in a widely used shared tool interface, measuring the use of the standard annotation vocabulary across 98,291 tools exposed by reachable remote servers in the official Model Context Protocol (MCP) registry. The fields are widely emitted but provide only coarse call-level hints, and none of the required capabilities is fully expressible. These results motivate reusable transactional contracts at the tool boundary.
