---
title: "SlotGuard: Stop Oversharing Private Local Context in LLM Agent Transcripts"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.17147"
tags: ["SlotGuard", "隐私保护", "智能体转录"]
---

# SlotGuard: Stop Oversharing Private Local Context in LLM Agent Transcripts

提出SlotGuard本地转录边界，用类型化槽位、格式保留合成值和会话图隐藏敏感数据，在受控智能体转录中将凭据泄露降至0%且任务成功率接近原始。

[阅读原文](https://arxiv.org/abs/2607.17147)

## 内容

arXiv:2607.17147v2 Announce Type: replace-cross
Abstract: LLM agents can expose private local context (e.g., paths, emails) and credentials (e.g., API keys) as agent observations (e.g., tool outputs, shell logs, and file reads) are appended to provider-bound transcripts. Existing placeholder redaction is brittle: it can miss embedded or cross-turn references, over-redact benign lookalikes, and destroy the structure useful for reasoning. We present SlotGuard, a local transcript boundary that can hide sensitive data while retaining agents' performance. SlotGuard rewrites structural bindings as typed, suffix-aware slots, replaces secrets with format-preserving synthetic values, links cross-turn references with a lightweight session graph, and restores raw values only inside the trusted runtime. On controlled repository-oriented agent transcripts, SlotGuard removes all 20,814 annotated structurally sensitive characters across 9,229 paths and reduces credential leakage to 0.0% across 852 planted values. It remains close to raw-transcript task success across four upstream models, while generic redaction drops to 2.5%. Deterministic transcript rewriting takes a median of 14.424 microseconds per agent turn, excluding the optional semantic detector. The code is publicly accessible at https://github.com/illinoisdata/SlotGuard.
