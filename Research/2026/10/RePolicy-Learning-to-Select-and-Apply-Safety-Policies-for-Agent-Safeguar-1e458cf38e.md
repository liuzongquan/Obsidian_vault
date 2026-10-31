---
title: "RePolicy: Learning to Select and Apply Safety Policies for Agent Safeguards"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.24275"
tags: ["RePolicy", "Agent安全", "策略选择"]
---

# RePolicy: Learning to Select and Apply Safety Policies for Agent Safeguards

提出RePolicy，联合学习安全策略选择与行为评估，构建PolicyTraj-20K数据集。

[阅读原文](https://arxiv.org/abs/2608.24275)

## 内容

arXiv:2608.24275v3 Announce Type: replace
Abstract: Agent safeguards must determine whether an agent's behavior violates the safety rules of the current task, environment, and user. Because these rules vary across contexts, a safeguard needs to select the relevant policy before judging the behavior. Existing policy-aware safeguards can apply a supplied policy, but generally assume that the correct policy is already known. They therefore do not learn how to select a policy from a library, even though an incorrect choice can lead to an incorrect safety judgment. We introduce RePolicy, a safeguard that jointly learns policy selection and safety assessment. Given an agent trajectory and a set of candidate policies, RePolicy selects the policy that best matches the situation, applies its requirements, and predicts whether the behavior is safe. We construct PolicyTraj-20K, a dataset of more than 20,000 agent trajectories annotated with applicable policies, safety labels, and explanations. We train RePolicy with supervised demonstrations followed by reinforcement learning, while randomizing policy order, identifiers, and distractors to reduce shortcut learning. Across six agent-safety benchmarks and 19 baselines, RePolicy-4B achieves leading overall safety-detection performance and improves policy-selection accuracy. These results show that safeguards can learn which safety requirements to use for assessing agent behavior.
