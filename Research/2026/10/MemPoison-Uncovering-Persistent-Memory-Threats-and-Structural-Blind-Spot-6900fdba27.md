---
title: "MemPoison: Uncovering Persistent Memory Threats and Structural Blind Spots in LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.14651"
tags: ["MemPoison", "记忆投毒", "Agent安全"]
---

# MemPoison: Uncovering Persistent Memory Threats and Structural Blind Spots in LLM Agents

发布MemPoison基准，含1227个案例，揭示LLM智能体持久记忆中的多记录与潜伏投毒风险。

[阅读原文](https://arxiv.org/abs/2607.14651)

## 内容

arXiv:2607.14651v2 Announce Type: replace-cross
Abstract: Persistent external memory enhances agent continuity but introduces persistent security vulnerabilities: adversarial content can be injected via standard interaction channels, retained across turns, and later distort downstream behavior. To address this challenge, we propose MemPoison, a comprehensive benchmark and analysis framework featuring 1227 hand-validated cases across four attack types, three injection channels, and three representative memory substrates, evaluated on seven open-weight and three closed-weight model families. We introduce a three-tier taxonomy: (L1) direct single-record corruption, (L2) compositional multi-record corruption and (L3) context-triggered dormant corruption. Our evaluations reveal a distinct defense frontier: while baseline write-time defenses, such as consistency checks, substantially suppress direct L1 attacks, they fail to reliably suppress L2 and L3 attacks. Through mechanistic influence decomposition (MID), we demonstrate structural blind spots in write-time defenses, which admit seemingly benign records that later become harmful through joint retrieval composition or trigger-conditioned activation. Our findings advocate for shifting from static filtering to adaptive, context-sensitive memory defense strategies.
