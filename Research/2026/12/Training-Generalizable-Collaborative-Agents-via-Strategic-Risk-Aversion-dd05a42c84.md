---
title: "Training Generalizable Collaborative Agents via Strategic Risk Aversion"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.21515"
tags: ["协作智能体", "风险厌恶", "泛化配对"]
---

# Training Generalizable Collaborative Agents via Strategic Risk Aversion

提出策略性风险厌恶作为归纳偏置，训练可与未见异构伙伴稳定协作的智能体。

[阅读原文](https://arxiv.org/abs/2602.21515)

## 内容

arXiv:2602.21515v3 Announce Type: replace-cross
Abstract: Many emerging agentic paradigms require agents to collaborate with one another (or people) to achieve shared goals. However, existing approaches to learning policies for such collaborative problems produce brittle solutions that fail when paired with new partners. We attribute these failures to a combination of free-riding during training and a lack of strategic robustness. To address these problems, we study the concept of strategic risk aversion and interpret it as a principled inductive bias for generalizable cooperation with unseen partners. While strategically risk-averse players are robust to deviations in their partner's behavior by design, we show that, in collaborative games, they also (1) can have better equilibrium outcomes than those at classical game-theoretic concepts like Nash, and (2) exhibit less or no free-riding. Inspired by these insights, we develop a multi-agent reinforcement learning algorithm that integrates strategic risk aversion into standard policy optimization methods. Our empirical results across collaborative benchmarks (including an LLM collaboration task) validate our theory and demonstrate that our approach consistently achieves reliable collaboration with heterogeneous and previously unseen partners across collaborative tasks.
