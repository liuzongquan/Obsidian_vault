---
title: "From Software Factory to Solution Factory: Bounded, Human-Gated Recursive Self-Improvement of an LLM Agent Pipeline Across Projects"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38501"
tags: ["递归自改进", "智能体流水线", "人工把关"]
---

# From Software Factory to Solution Factory: Bounded, Human-Gated Recursive Self-Improvement of an LLM Agent Pipeline Across Projects

生产环境有界递归自改进软件工厂积累104条规则并转移123份，但每任务改进提案数从0.40升至1.50。

[阅读原文](https://arxiv.org/abs/2611.38501)

## 内容

arXiv:2611.38501v1 Announce Type: cross
Abstract: Recursive self-improvement of AI agents is usually studied as open-ended self-rewriting scored by a benchmark. We study a bounded form in production: an LLM software factory that turns its failures into written rules, carries them across projects, and changes its own scripts only through proposals a human approves. Across 6 repositories it accumulated 104 rules, ported 123 copies between repositories and received 96 improvement proposals. We tested four claims against tests fixed in advance. No ported rule recorded a recurrence in its new repository, while 5 of 104 rules recorded one where they were written: weak, self-reported support for transfer. Rules that named a mechanical check recurred at least as often as prose rules; a short Poisson model shows how this comparison can be confounded by how often the guarded failure occurs. The deterministic gates guarding the loop had defects their own harness missed: of 10 gate defects, the harness found 0 and an independent second agent found 8. Proposals per delivered task, our proxy for human load, did not fall: they went from 0.40 to 1.50 across 4 project-to-project steps. The same loop built a non-software pipeline, the one that wrote this paper, which we present as a step from a software factory to a solution factory.
