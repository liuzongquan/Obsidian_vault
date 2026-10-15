---
title: "A Self-Defining Operator for Distributed Applications"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14547"
tags: ["自定定义运维体", "LLM运维", "事件诊断"]
---

# A Self-Defining Operator for Distributed Applications

提出自定定义运维体SDO，将已解决事件蒸馏为可复用剧本与检测器脚本，仅在检测器触发时调用LLM，在11个开源微服务应用上将复发性故障解决时间缩短52%。

[阅读原文](https://arxiv.org/abs/2610.14547)

## 内容

arXiv:2610.14547v2 Announce Type: cross
Abstract: To operate distributed applications with high availability, operators must rapidly diagnose and mitigate any incident. LLM-based agents can help, but unlike experienced human operators they do not improve as they handle more incidents. Each investigation starts from scratch, re-deriving likely causes and re-testing hypotheses even when a similar fault was resolved in the past. We present a self-defining operator (SDO) that improves with time by updating its operational behavior and memory. When SDO resolves an incident, it distills that experience into playbooks, which describe reusable diagnostic instructions for future incidents with similar faults, and detectors, scripts that take application telemetry as input and output relevant playbook(s). SDO continuously runs the detectors and invokes LLMs only when one fires, so its token cost scales with incident count rather than with operational time. Across 11 open-source microservice applications, SDO cuts resolution time by 52% on recurring faults while keeping per-incident cost low. SDO is open source at https://github.com/self-defining-systems/sdo.
