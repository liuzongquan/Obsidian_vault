---
title: "Evaluating Rational Contracting in Natural Language"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-24T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.10475"
tags: ["ContractSim", "语言合约", "LLM智能体"]
---

# Evaluating Rational Contracting in Natural Language

提出理性合约框架与ContractSim评测，发现LLM智能体在低环境不确定性下可达成有效合约，高不确定性下表现不如启发式基线且常为获利违约。

[阅读原文](https://arxiv.org/abs/2608.10475)

## 内容

arXiv:2608.10475v2 Announce Type: replace-cross
Abstract: The emergence of language-based AI agents promises to transform the scope of machine economic activity. Instead of just proposing bids or following hard-coded protocols, such agents can be used to negotiate and execute agreements in natural language. However, most evaluations of these abilities have focused on one-off exchanges or simple economic games, leaving open the rich space of time-extended, contingent, and incomplete contracts expressible in language; they also focus on raw profit, without measuring the qualities required for trustworthy contracting. We address this by formulating a rational framework for how agents should negotiate and perform natural language contracts in uncertain multi-step environments. Using this framework, we develop metrics and baselines for quantifying rational and cooperative play. We instantiate our framework in ContractSim, an evaluation suite where two players negotiate and execute a multi-turn supplier contract under environmental and inter-player uncertainty. We find that LLM-based agents agree on efficient contracts when environmental uncertainty is low, but under high uncertainty, often fail to negotiate satisfiable, efficient, or mutually beneficial contracts, underperforming even heuristic baselines. When executing contracts, LLM agents are also frequently uncooperative, violating contracts for extra profit even when they are easy to satisfy. These findings highlight room for improvement in the design of language agents that can negotiate and execute contracts both rationally and cooperatively.
