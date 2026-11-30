---
title: "CephMaestro: A Safety-Gated AI Agent for Natural-Language Ceph Storage Management"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35236"
tags: ["CephMaestro", "Ceph管理", "安全门控"]
---

# CephMaestro: A Safety-Gated AI Agent for Natural-Language Ceph Storage Management

提出CephMaestro，用安全门控LLM Agent管理Ceph，最佳模型目标达成率91.3%。

[阅读原文](https://arxiv.org/abs/2611.35236)

## 内容

arXiv:2611.35236v1 Announce Type: cross
Abstract: Managing Ceph storage clusters is challenging because operators must reason across interacting subsystems such as OSDs, placement groups, pools, CRUSH topology, and recovery behavior, and many tasks require multi-step diagnosis and careful verification. Large language models (LLMs) could reduce this burden through natural-language management, but two challenges arise. First, storage management is safety-critical: incorrect actions can cause outages, data loss, recovery storms, or severe client-I/O disruption. Second, large proprietary LLMs are expensive and slow for interactive operations, motivating designs that work with smaller open-source models.
This paper presents CephMaestro, a safety-gated AI agent for natural-language Ceph storage management. CephMaestro uses an LLM to interpret operator intent, select tools, and construct workflows, while separating model-driven planning from deterministic execution control. It exposes 112 typed Ceph tools, combines a fast path for simple requests with a bounded ReAct-style loop for multi-step workflows, and mediates state-changing actions through a deterministic action engine that performs risk classification, confirmation gating, dry-run handling, rate limiting, and audit logging. We evaluate CephMaestro with five locally served open-source models on 122 Ceph management prompts. ReAct-style execution consistently improves workflow completion, with the best model reaching 91.3% goal achievement; deterministic shortcuts raise this to 91.9% while cutting average latency from 90.3s to 3.8s. The safety layer achieves 100% risk-classification accuracy on 95 labeled actions and gates all 37 high-risk workflow cases with zero observed unsafe leaks. These results show that smaller open-source LLMs can support useful Ceph management when model planning is constrained by storage-aware execution control.
