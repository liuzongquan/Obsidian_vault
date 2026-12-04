---
title: "DP-Bits: Bounding the Influence of Untrusted Data on AI Agent Planners with Priced Guidance"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05556"
tags: ["DP-Bits", "提示注入防护", "Agent安全"]
---

# DP-Bits: Bounding the Influence of Untrusted Data on AI Agent Planners with Priced Guidance

提出DP-Bits用比特预算可证明地限制不可信数据提示对规划器的影响，在AgentDojo与AgentDyn上兼顾效用与安全。

[阅读原文](https://arxiv.org/abs/2612.05556)

## 内容

arXiv:2612.05556v1 Announce Type: cross
Abstract: Prompt injection can turn AI agents against their users through instructions hidden in untrusted data. Methods for secure-by-design agentic control therefore adopt a pattern where a planner agent is isolated from untrusted data and writes code that an interpreter runs, at the cost of substantially reduced utility. Recent methods recover utility by giving the planner agent limited hints about the data, but without a provable bound on their influence, they cannot rule out adaptive attacks. We propose DP-Bits, which provably bounds the influence of hints by giving each source of untrusted data a budget in bits, measured through a priced guidance protocol. The planner agent asks a reader model multiple-choice questions and predicts each answer, and DP-Bits lets the answer deviate from this prediction only by a bounded factor, charging the source more bits the less the planner expected the answer. Our evaluation on AgentDojo and AgentDyn shows that (i) DP-Bits with Qwen3.8-27B keeps much of the utility of an agent without a defense, (ii) adaptive attacks undermine methods that give hints without a provable bound, (iii) DP-Bits bounds the influence of every answer by construction, whereas the influence of a free-text hint is hard to measure after the fact, and (iv) stronger models solve more tasks at the same budget, so DP-Bits scales with model capability. Pricing untrusted data in bits thus gives users of agentic systems fine-grained control over the security-utility trade-off, with a provable guarantee.
