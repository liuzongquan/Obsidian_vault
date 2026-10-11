---
title: "Accurate but Not Humble: Evaluating Epistemic Humility in LLM Agents under Knowledge Conflict"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 77
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12360"
tags: ["认知谦逊", "知识冲突", "Agent评估"]
---

# Accurate but Not Humble: Evaluating Epistemic Humility in LLM Agents under Knowledge Conflict

提出ISE轨迹维度评估LLM Agent认知谦逊，发现高任务准确率未必对应更高的认知谦逊。

[阅读原文](https://arxiv.org/abs/2610.12360)

## 内容

arXiv:2610.12360v1 Announce Type: new
Abstract: When retrieved evidence contradicts an agent's prior beliefs, does it revise its answer, acknowledge uncertainty, or persist with an incorrect conclusion? Existing evaluations of agentic systems focus primarily on task success, offering limited insight into how agents handle such conflicts. We propose to evaluate agents on epistemic humility (EH): the agent's willingness to recognize, act on, and communicate uncertainty during task execution. We operationalize EH through three trajectory-level behavioral dimensions: Identify, Solve, and Escalate (ISE). Through knowledge conflict, situations where the backbone language model's parametric knowledge contradicts the evidence it encounters, or where two contextual sources disagree, we evaluate two conflict settings: (1) controlled conflict and (2) naturally occurring conflict during multi-step agentic execution, each paired with matched no-conflict controls. Evaluating four agents, we find that higher task accuracy does not necessarily correspond to greater epistemic humility: some high-accuracy configurations recognize conflicts during execution but do not communicate unresolved uncertainty in their incorrect final answers. Trajectory-level analysis further reveals that agents frequently detect conflicts in early steps of execution but fail to maintain or resolve them in later steps. Finally, we show that model-level interventions can improve EH, but often at the cost of task accuracy, suggesting that epistemic humility emerges from the interaction among the backbone model, agent harness, and evaluation environment.
