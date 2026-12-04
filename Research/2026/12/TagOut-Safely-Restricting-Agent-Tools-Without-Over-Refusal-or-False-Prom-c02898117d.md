---
title: "TagOut: Safely Restricting Agent Tools Without Over-Refusal or False Promises"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04470"
tags: ["TagOut", "工具限制", "过度拒答"]
---

# TagOut: Safely Restricting Agent Tools Without Over-Refusal or False Promises

TagOut在运行时限制可用工具并附替代提示，实现零受限调用并降低误拒率。

[阅读原文](https://arxiv.org/abs/2612.04470)

## 内容

arXiv:2612.04470v1 Announce Type: new
Abstract: AI agents often run in restricted sessions where some tools must stay off, like a temporary chat without memory or a read-only mode. Banning an attached tool in the prompt often causes models to refuse harmless requests or call it anyway. Silently hiding the tool leaves the model unaware of the limit, so it may confidently promise actions it cannot perform. We introduce TagOut, a training-free defense that enforces a single allowed-tool list at runtime while updating what the model sees. It drops restricted tool definitions and adds a brief redirect notice explaining what is unavailable and how to help instead. Across three agent domains, TagOut executes zero restricted calls and eliminates false promises. Compared with prompt bans, it turns dead ends into helpful responses and lowers OR-Bench-Hard false refusals even below an unrestricted agent.
