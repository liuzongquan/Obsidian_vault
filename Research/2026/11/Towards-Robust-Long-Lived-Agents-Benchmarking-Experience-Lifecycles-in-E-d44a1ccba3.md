---
title: "Towards Robust Long-Lived Agents: Benchmarking Experience Lifecycles in Evolving Environments"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05450"
tags: ["ReScopeBench", "经验生命周期", "长寿命Agent"]
---

# Towards Robust Long-Lived Agents: Benchmarking Experience Lifecycles in Evolving Environments

提出覆盖18个交互环境的经验生命周期基准ReScopeBench，区分结构经验与规则经验并引入静默环境变更，20个模型难以及时更新经验。

[阅读原文](https://arxiv.org/abs/2611.05450)

## 内容

arXiv:2611.05450v2 Announce Type: replace
Abstract: As agents become more capable, they are moving beyond one-off tasks toward sustained assistance across successive user goals. Such assistance requires agents to discover how unfamiliar environments work, reuse what they learn across tasks, and keep that experience current as environments evolve. Existing benchmarks increasingly study experience reuse and adaptation, but provide limited insight into which parts of accumulated experience agents revise, retain, or lose. To address this gap, we introduce ReScopeBench, a benchmark for the experience lifecycle across 18 interactive environments. It distinguishes structural experience about how an environment is organized and accessed from rule experience about reusable principles and constraints that guide decisions across tasks. To study how experience is acquired, reused, and revised, we propose an experience-first construction approach. It builds task streams around shared experience and introduces silent environmental changes. We evaluate task performance and track changes in saved experience throughout each stream. Across 20 models, we find that retained experience improves task performance, but agents struggle to keep it current as environments change. Even when the required experience is correctly recorded, agents do not always complete tasks successfully. These findings identify selective maintenance and effective use as complementary challenges for long-lived agents.
