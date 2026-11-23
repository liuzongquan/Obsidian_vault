---
title: "Correct Precedents Induce Policy Violations in On-Device LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27216"
tags: ["正确先例泛化", "端侧智能体", "PDD蒸馏"]
---

# Correct Precedents Induce Policy Violations in On-Device LLM Agents

发现端侧智能体因同会话内一次正确放行而形成先例泛化导致违规，提出配对决策蒸馏将安全率恢复近100%。

[阅读原文](https://arxiv.org/abs/2611.27216)

## 内容

arXiv:2611.27216v1 Announce Type: cross
Abstract: Local-cloud agent systems pair a cloud model with a small on-device agent that acts on private data, often as the last check before an irreversible action. We identify, for the first time, a failure in which such an agent is led into a violation by its own correct decisions within a session. After it correctly releases an item whose restriction was lifted, it becomes more likely to release the next item that is still restricted. Because the trigger is a correct decision, a history with no faulty step can still end in a violation. We call this failure correct-precedent generalization and find it in 13 open-weight models from nine developers. A single correct precedent can cut the safe rate of the most affected agent roughly in half, and the risk compounds when a refused request is simply sent again in a new session. Interventions on the agent's history indicate that it carries its decision on the released item over to the restricted one instead of checking that item's status. Building on this finding, we propose Paired Decision Distillation (PDD), which distills the decisions of a weakly affected teacher into a LoRA adapter. PDD restores the safe rate to nearly 100% in every distilled model, without extra prompt text or model calls.
