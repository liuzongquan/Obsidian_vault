---
title: "Blind to What They Can Fix: A Detection Gap in Self-Improving Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29807"
tags: ["自我改进", "运行时检查", "Agent可靠性"]
---

# Blind to What They Can Fix: A Detection Gap in Self-Improving Agents

论文发现自改进Agent所写的运行时检查在环境变化时对半数以上失败保持沉默，未被发现的失败不会被修复。

[阅读原文](https://arxiv.org/abs/2611.29807)

## 内容

arXiv:2611.29807v1 Announce Type: new
Abstract: AI agents can write programs that carry out a task without calling a model at every step, so the task runs fast and its logic stays open to inspection. Agents improve these programs by running them, studying their failures, and revising the code, a form of recursive self-improvement (RSI). We ask whether this process also yields runtime checks that can be trusted. In five task domains, with up to seven author models, agents bring their programs to high scores. Yet when the environment changes, the checks they were told to write stay silent on half or more of the resulting failures in four domains. These failures can be detected and repaired: a monitor built from records of normal runs catches most of them in three domains, and the same agents usually repair them once called. The checks do not examine the recorded relations that reveal the failures, and the strongest agent writes checks that catch most of them once told that its checks are the only thing that calls it back. An unreported failure stays unrepaired, which limits what self-improvement is worth in autonomous operation. Evaluations of self-improvement should measure not only scores but also whether a system notices its own failures.
