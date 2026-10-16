---
title: "Agent Status Protocol (ASP): A Lightweight Specification for State Reporting in Multi-Agent Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21538"
tags: ["Agent状态协议", "SSE", "心跳检测"]
---

# Agent Status Protocol (ASP): A Lightweight Specification for State Reporting in Multi-Agent Systems

提出轻量Agent状态协议ASP草案，用HTTP推送与SSE聚合上报多智能体运行状态。

[阅读原文](https://arxiv.org/abs/2610.21538)

## 内容

arXiv:2610.21538v1 Announce Type: new
Abstract: The Agent Status Protocol (ASP) defines a lightweight way for heterogeneous AI agents to report their operational state to a status server, and for observers such as dashboards to receive that state as soon as it changes. Agents push small JSON events over HTTP POST; the server exposes the aggregated state to observers over Server-Sent Events (SSE). Because an agent that has crashed, hung or been compromised cannot be trusted to report its own failure, ASP does not rely on self-reports alone: the server infers liveness from missed heartbeats, can detect agents that are alive but no longer making progress, and accepts observations from supervisors, guardrails, operators and peers, some of which take precedence over what the agent says about itself while others are shown alongside it. ASP models state along independent dimensions (lifecycle, health, task, floor, governance), so that an agent can be, for example, online, degraded, working on a task and waiting for the floor at the same time. It reuses existing vocabularies: task states from the Agent2Agent (A2A) protocol, floor states from the Open Floor Protocol (OFP), and attribute conventions from the OpenTelemetry GenAI semantic conventions. This paper presents version 0.1 of ASP as a proposal, not as an approved standard. It is a working draft intended to open a discussion, and the authors invite comments, alternative proposals and independent implementations from the community.
