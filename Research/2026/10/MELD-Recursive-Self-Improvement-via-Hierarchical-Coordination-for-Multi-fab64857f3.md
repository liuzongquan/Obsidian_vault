---
title: "MELD: Recursive Self-Improvement via Hierarchical Coordination for Multi-Agent Scientific Discovery"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24454"
tags: ["MELD", "多智能体科研", "递归自改进"]
---

# MELD: Recursive Self-Improvement via Hierarchical Coordination for Multi-Agent Scientific Discovery

提出MELD分层测试时训练框架，联合协调者与科学家策略在22项科研任务中20项最佳。

[阅读原文](https://arxiv.org/abs/2610.24454)

## 内容

arXiv:2610.24454v1 Announce Type: new
Abstract: Multi-agent scientific discovery with large language models raises a coupled learning problem: research assignments determine both which experiments are pursued and the experiences from which agents adapt. We introduce MELD, a unified hierarchical test-time training framework that jointly adapts a team-level Coordinator policy and agent-level individual Scientist policies within a single discovery process. The Coordinator generates a joint portfolio of search branches and research directives over a shared derivation tree, while Scientists develop hypotheses and execution plans implemented by a shared frozen Executor. Both levels receive alternating GRPO-style parameter updates under a shared smooth best-of-budget objective, allowing team organization and individual research behavior to co-evolve in a recursive self-improvement loop. Our analysis establishes objective alignment for the hierarchy, characterizes conditions for coordination gains over independent parallel discovery and the first-order benefit of private adaptation, and derives a finite-budget regret bound for adapted models. On 22 MLGym and MLE-bench tasks, MELD is best on 20 of them and achieves the highest aggregate normalized scores on MLGym, using a 4B backbone for coordination and research. Most baselines use proprietary Scientists, and all systems share one frozen Executor.
