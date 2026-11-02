---
title: "When Should AI Agents Ask? Clarification Requests Under Limited Human Attention"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41129"
tags: ["PCP", "澄清请求", "多智能体"]
---

# When Should AI Agents Ask? Clarification Requests Under Limited Human Attention

研究多智能体共享有限人类注意力时的提问决策，提出PCP策略，合成基准平均成本仅比最优高0.07%。

[阅读原文](https://arxiv.org/abs/2610.41129)

## 内容

arXiv:2610.41129v1 Announce Type: new
Abstract: AI agents increasingly carry out delegated tasks in parallel, with one person overseeing several of them at once. In practice, an agent often lacks information its task requires, such as an unstated preference, constraint, or specification. It can ask the human to clarify, or it can search for the information itself, for example in past records, which takes time and effort and may fail. In this paper, we study how to coordinate these decisions across several agents that share one human with limited attention. We build a stylized model in which each agent can search, ask, or continue the parts of its task that do not depend on the missing information, and we formulate the problem as a dynamic program. We first show that whether an agent should ask depends on more than its own uncertainty: an agent with other work to do can be better off asking earlier, and which question the human should answer first depends on all waiting questions, so no ranking computed agent by agent is optimal. We then propose the Pairwise Coordination Policy (PCP), which uses exact one- and two-task problems to estimate how pairs of tasks delay each other when they share the human. Theoretically, PCP is exactly optimal when at most two requirements remain unresolved and costs at most twice the optimum when every unresolved requirement must be resolved by the human. We evaluate PCP on 864 synthetic cases and in a case study with LLM agents. On the synthetic benchmark, PCP's mean gap to optimal cost is 0.07%, and it reduces cost by an average of 18-31% relative to three standard rules for when to ask. In the LLM case study, agents completed every task correctly, and PCP achieved the lowest mean cost in all tested settings.
