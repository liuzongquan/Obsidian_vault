---
title: "Selective Verification in Multi-Agent Orchestration with Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28173"
tags: ["多智能体验证", "选择性检查", "投票模型"]
---

# Selective Verification in Multi-Agent Orchestration with Large Language Models

用九票精确模型分析多智能体编排中验证器何时应介入，比较检查接近票与随机检查的错误率。

[阅读原文](https://arxiv.org/abs/2611.28173)

## 内容

arXiv:2611.28173v1 Announce Type: cross
Abstract: Agents can agree because they relied on the same flawed evidence. We use an exact model of nine binary votes to examine when a verifier should intervene. In the main comparison, workers err 20 percent of the time under ordinary conditions, shared failures occur in 10 percent of cases, and the verifier errs 2 percent of the time in either state. When worker error during a shared failure is 80 percent, checking close votes yields 7.93 percent verdict error, compared with 9.06 percent for random checks at the same expected check rate. The ordering reverses at 90 percent worker error during failure. At the matched check rate for that regime, checking close votes yields 9.98 percent error, random checks yield 9.41 percent, and ranking checks by their expected error reduction yields 6.73 percent. The model also shows that passing branch vote counts preserves the flat majority and reduces the number of messages the root receives. A design guide and a documentation audit of four Python frameworks translate these findings into implementation choices.
