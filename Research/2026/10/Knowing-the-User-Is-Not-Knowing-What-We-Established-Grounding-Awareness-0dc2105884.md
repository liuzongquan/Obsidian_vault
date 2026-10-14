---
title: "Knowing the User Is Not Knowing What We Established: Grounding Awareness in Personal Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18684"
tags: ["个人智能体", "记忆", "Grounding Layer"]
---

# Knowing the User Is Not Knowing What We Established: Grounding Awareness in Personal Agents

提出Grounding Awareness基准，发现记忆强不等于能区分已接受与未确认提议，并提供免训练的Grounding Layer显著改善智能体行为。

[阅读原文](https://arxiv.org/abs/2610.18684)

## 内容

arXiv:2610.18684v1 Announce Type: new
Abstract: Personal-agent memory has largely focused on learning what users know, prefer, and want. However, knowing the user does not necessarily mean knowing what the user and the agent have established together. An assistant's proposal should not become an authorized instruction merely because it is remembered. We introduce Grounding Awareness, the ability to distinguish accepted, unacknowledged, revised, and scoped arrangements when selecting actions. We develop a controlled benchmark to test whether agents can tell the difference between proposals users have accepted and those they have not, and whether they apply accepted arrangements only where appropriate. Across multiple agents and memory systems, we find that strong memory performance does not ensure Grounding Awareness. More surprisingly, providing more complete user information can increase execution of unacknowledged proposals, while persistent memory can cause agents to treat these proposals as if they were user instructions. We trace these failures through memory writing, retrieval, and action selection. Finally, we introduce Grounding Layer, a lightweight, training-free extension that explicitly tracks grounding status and checks consequential actions, substantially improving agent behavior without modifying models or memory systems.
