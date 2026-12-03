---
title: "COBRA: Contextual Bandit Algorithm for Ensuring Truthful Strategic Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2505.23720"
tags: ["COBRA", "上下文赌博机", "策略性上报"]
---

# COBRA: Contextual Bandit Algorithm for Ensuring Truthful Strategic Agents

提出上下文赌博机算法COBRA，无需金钱激励抑制多Agent虚报，并给出遗憾与偏离收益界。

[阅读原文](https://arxiv.org/abs/2505.23720)

## 内容

arXiv:2505.23720v2 Announce Type: replace-cross
Abstract: This paper considers a contextual bandit problem involving multiple agents, where a learner sequentially observes the contexts and the agents' reported arms, and then selects the arm that maximizes the system's overall reward. Most existing work in contextual bandits assumes that agents always truthfully report their arms, which is unrealistic in many real-life applications. For instance, consider an online platform with multiple sellers; some sellers may misrepresent product features to maximize reward, such as having the platform preferentially recommend their products to its users. To address this challenge, we propose an algorithm, COBRA, for contextual bandit settings involving strategic agents that disincentivizes their strategic behavior without using any monetary incentives. Under truthful reporting, COBRA has sub-linear regret and, with high probability, never eliminates a truthful agent. Under over-reporting, COBRA's regret and the gain of a deviating agent are bounded conditionally and degrade gracefully with how well the other agents' observations cover the deviating agent's features. Experimental results also validate our theoretical results and the different performance aspects of COBRA.
