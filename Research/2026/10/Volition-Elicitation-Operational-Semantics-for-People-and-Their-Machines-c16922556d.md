---
title: "Volition Elicitation: Operational Semantics for People and Their Machines"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 64
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.14138"
tags: ["意愿守卫事务", "GLP", "智能手机应用"]
---

# Volition Elicitation: Operational Semantics for People and Their Machines

建立从意愿守卫多智能体原子事务到GLP的抽象级联并证其正确性，在社交图、社交网络与货币平台演示。

[阅读原文](https://arxiv.org/abs/2607.14138)

## 内容

arXiv:2607.14138v2 Announce Type: replace-cross
Abstract: The most prevalent distributed systems today include people and their personal machines (smartphones), and computations in them are driven by people's volitions. Volition-guarded multiagent atomic transactions were proposed as an abstract specification language for such systems, in which a transaction has a precondition on the machine states of its participants and is guarded by the volitions of some of them.
Here we develop an abstraction cascade that derives smartphone apps from such specifications and prove it correct down to the base programming language, GLP. The cascade consists of: (1) communicating volitional agents (CVA), which implement every local volition-guarded specification with simple guards, correctly, and completely for its strongly fair runs, by two-phase commit coordinated by the initiating agent; (2) volition-guarded GLP (vGLP), an extension of GLP with volitional procedures, whose goals put an interactively-typed question to the person, into which that implementation compiles; and (3) GLP, which implements vGLP by eliciting the person's answers through the widgets of their interactive types, correctly, and completely for complete widgets. We demonstrate the approach on three grassroots platforms --- a social graph, a social network, and currencies: a compiler carries the social graph and the currencies down the cascade to GLP programs that run with scripted persons, and earlier programs of the three run as mini-apps of one smartphone app.
