---
title: "When Every Rollout Fails: Splicing Learner-Conditioned Options into Long-Horizon Agent RL"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34777"
tags: ["全失败组", "SPLICE", "长程AgentRL"]
---

# When Every Rollout Fails: Splicing Learner-Conditioned Options into Long-Horizon Agent RL

提出SPLICE从失败轨迹拼接局部训练目标，较GRPO提升2.8-9.8个百分点。

[阅读原文](https://arxiv.org/abs/2611.34777)

## 内容

arXiv:2611.34777v1 Announce Type: cross
Abstract: Group-based reinforcement learning with verifiable rewards often yields all-fail groups on long-horizon agent tasks: every sampled trajectory receives zero reward, leaving group-relative methods without a reward-based policy gradient. A common remedy supplies complete solutions from a stronger model, but full trajectories are expensive and expose the learner to long off-policy histories. We introduce SPLICE, which constructs local training targets from failed current-policy trajectories online. For each all-fail group, a proposal model selects a splice point in a current-policy trajectory and generates several bounded options from that point. We estimate each option's value using repeated current-policy continuations, convert positive estimates into a return-weighted local target, and fit the current policy on the options. We evaluate SPLICE across two policy families on two long-horizon agent tasks, Software Engineering with SWE-bench Verified and Deep Research with BrowseComp-Plus. SPLICE outperforms GRPO and full-trajectory guidance baselines in all four settings, improving over GRPO by 2.8--9.8 percentage points. On initially failed SWE tasks, it raises GRPO's graduation rate by 10.8 percentage points. Further experiments show that SPLICE improves performance while reducing costly proposal-model computation.
