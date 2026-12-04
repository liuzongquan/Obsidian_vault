---
title: "Which Read Supplied That Reply? Auditing Shared and Cached MCP Work"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04590"
tags: ["MCP", "缓存审计", "调用溯源"]
---

# Which Read Supplied That Reply? Auditing Shared and Cached MCP Work

研究区分发起、执行与接收请求三种角色，测量MCP应用与追踪工具记录的审计信息覆盖度。

[阅读原文](https://arxiv.org/abs/2612.04590)

## 内容

arXiv:2612.04590v1 Announce Type: new
Abstract: An assistant asks a tool for a report. The reply is correct, but it does not say whether the tool read the file, joined another request already reading it, or reused an older result. Those are different answers to an audit question. We separate the request that started the work, the call that performed it, and the requests that received the result. We measure what published MCP applications and tracing tools record about these roles, checking their answers against independent records of tool calls, file opens, cache writes, and deliveries. Native tracing recovered delegation when the required spans were retained. A stock cache flag distinguished later hits but grouped a caller that shared pending work with the caller that started it. In ten FastMCP runs, application-provided producer references survived the native cache path; complete write history also identified the tested fills. Existing provenance and workflow systems provided additional positive controls. These results identify which records can answer which audit questions, without treating missing information as a failed or unauthorized operation.
