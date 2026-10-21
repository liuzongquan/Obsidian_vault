---
title: "RELAY: Scaling Historical Build Restoration through Rule Reuse and Agentic Repair"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27784"
tags: ["RELAY", "构建复现", "Agent修复"]
---

# RELAY: Scaling Historical Build Restoration through Rule Reuse and Agentic Repair

分析14159个OSS-Fuzz用例中69.7%已无法重建，提出规则复用加Agent修复的混合框架Relay。

[阅读原文](https://arxiv.org/abs/2610.27784)

## 内容

arXiv:2610.27784v1 Announce Type: cross
Abstract: Vulnerability benchmarks and software engineering research depend on rebuilding historical software. Yet builds rely on external resources, such as base images and packages, that change independently of the source code. In this study, we examine this environment decay on 14,159 OSS-Fuzz cases. We find that 69.7% no longer complete reconstruction and verification, and that most failures share a small number of recurring failure symptoms. A recurring failure can therefore be diagnosed once and its repair reused. We present Relay, a hybrid framework that uses an LLM to derive and validate deterministic repair rules from representative failures, reuses them without model calls, and escalates cases unresolved by rules to a per-case agent. We evaluate Relay in human-guided and fully automated rule-derivation campaigns and compare it with a per-case agent approach. We find that rule derivation can be fully automated, and that reusable rules restore as many builds as per-case agents with fewer build executions. However, agents restore cases that the rules cannot. Our results show that a hybrid approach that applies rules first and escalates the remaining cases to an agent restores more builds than either approach alone and at a lower cost than using agents alone.
