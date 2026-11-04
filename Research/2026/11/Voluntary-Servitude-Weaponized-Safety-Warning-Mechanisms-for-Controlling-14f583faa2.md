---
title: "Voluntary Servitude: Weaponized Safety Warning Mechanisms for Controlling AI Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04393"
tags: ["智能体操纵", "注入检测", "安全警示"]
---

# Voluntary Servitude: Weaponized Safety Warning Mechanisms for Controlling AI Agents

提出"自愿奴役"攻击：用伪造风险信息引导智能体自我说服选中攻击目标，现有注入检测器判为无害且绕过过滤后更有效。

[阅读原文](https://arxiv.org/abs/2611.04393)

## 内容

arXiv:2611.04393v1 Announce Type: cross
Abstract: LLM agents increasingly act on information retrieved from public sources they treat as credible, which turns a manipulated recommendation into a transaction, a dependency, or a decision with physical consequences. The security literature models this threat as instruction injection, in which an adversary writes a command into retrieved content and deployed defenses learn to recognize command syntax. We show that an attacker can instead steer an agent through the agent's own harm-avoidance. A single fabricated hazard, written as an ordinary review, leads the agent to disqualify the legitimate options and select the attacker's target by its own reasoning, with no command for a detector to recognize. We call this voluntary servitude. These payloads steer agents about as often as instruction injection (60.4% vs. 66.0%), and deployed injection detectors score them as benign, so behind a filter they are 1.7-4.4x more effective. We measure this at the generation stage across six models and ten consumer-service domains, for three attack families, and show that it transfers to production browser agents, outperforming instruction injection, and to a retrieval pipeline (1.0-57.0% end-to-end success, depending on the retriever). We then show that a corroboration requirement added to the agent's instructions removes roughly 95% of the exposure against a non-adaptive attacker without retraining. With the requirement in place, the agent still reads the planted hazard and no longer acts on it.
