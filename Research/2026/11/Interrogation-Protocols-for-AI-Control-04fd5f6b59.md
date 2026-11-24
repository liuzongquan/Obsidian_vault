---
title: "Interrogation Protocols for AI Control"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30583"
tags: ["AI控制", "审讯协议", "BashArena"]
---

# Interrogation Protocols for AI Control

在BashArena上测试审讯协议，1%审计预算下安全性从72.6%升至79.5%，大部分增益可由具体疑点获得。

[阅读原文](https://arxiv.org/abs/2611.30583)

## 内容

arXiv:2611.30583v1 Announce Type: new
Abstract: As the intelligence of an AI agent increases relative to a trusted monitor, so does the risk that the monitor will fail to understand the agent's actions or to evaluate them confidently. We introduce interrogation protocols to a high-stakes AI control setting, and allow the monitor to ask the untrusted agent questions about confusing actions. For interrogation to improve safety, a weaker model must be able to distinguish misleading explanations produced by an attack policy from genuine ones produced by an honest policy. We find that on a held-out subset of BashArena, an interrogation protocol improves safety at a 1% audit budget from 72.6% for an actions-only baseline, which does not use interrogations, to 79.5% (+7.0 pp [+0.9, +20.1], 95% paired bootstrap interval), but most of this uplift can be captured by having a trusted model state a specific concern. More broadly, our work suggests that interrogating agents can improve safety, allowing monitors to catch more attacks at a larger capability gap.
