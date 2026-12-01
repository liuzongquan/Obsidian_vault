---
title: "HGC: Preserving Organizational Control When Switching AI Agent Providers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40109"
tags: ["Agent治理", "供应商切换", "HGC"]
---

# HGC: Preserving Organizational Control When Switching AI Agent Providers

提出主机治理契约HGC，允许更换AI Agent运行时同时保留组织授权与执行记录。

[阅读原文](https://arxiv.org/abs/2611.40109)

## 内容

arXiv:2611.40109v1 Announce Type: new
Abstract: Organizations increasingly use AI agents from different providers and need the freedom to replace them. Yet connecting a new agent to the same tools does not ensure that it follows the same organizational rules. One system may treat an approval as permission for a single action, while another may extend it to an entire session. A failed call may also have changed an external system even when no result was recorded. We propose the Host Governance Contract (HGC), a provider-independent agreement that keeps organizational authority and execution history under the control of a host (the system responsible for enforcing organizational policies and maintaining execution records) while allowing the agent runtime to change. HGC defines five linked records and eight obligations covering authorization of individual actions, controlled execution, uncertain outcomes, and provider handover. We illustrate the contract through a procurement scenario, discuss its application to software delivery and protected-data disclosure, compare existing agent tools and enterprise platforms, present conditional safety arguments, and propose 13 conformance tests. HGC relies on trusted enforcement, complete mediation of governed actions, and crash-safe execution state. It does not guarantee exactly-once effects in external services. Its central contribution is a precise criterion for replacing AI agent runtimes while preserving organizational control and the meaning of prior decisions, execution records, and unresolved actions.
