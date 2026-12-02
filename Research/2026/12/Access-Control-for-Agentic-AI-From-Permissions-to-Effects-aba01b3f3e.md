---
title: "Access Control for Agentic AI: From Permissions to Effects"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40914"
tags: ["AGAC", "智能体权限", "访问控制"]
---

# Access Control for Agentic AI: From Permissions to Effects

论文提出以任务范围效果为核心的AGAC智能体访问控制模型，含五个控制平面。

[阅读原文](https://arxiv.org/abs/2611.40914)

## 内容

arXiv:2611.40914v2 Announce Type: replace
Abstract: AI agents do not merely request access; they choose what to request. An agent's plan, not its user, determines the accesses, disclosures, and external effects for which authority is needed, and that plan is revised as the task unfolds. Sixty years of access-control design, from access matrices to RBAC, ABAC, usage control, and zero trust, presupposes that the set of protected requests is fixed by code the principal trusts. Agentic AI breaks this presupposition. We trace the field's lineage and identify seven fractures along which agents break the grammar of authorization: self-authored execution paths, effectful delegation, context that informs decisions without carrying authority, translation loss across system boundaries, stateful and revocable authority, and a substrate that no longer serves humans alone: the web is being standardized for human-agent-robot use, from browser-level tools and inter-agent protocols to robots that act physically. We then propose AGAC, an agentic access-control model with five control planes-grant, plan, delegation, flow, and state-in which authority is a task-scoped set of effects rather than a list of tool permissions. We state five results, each under an explicit hypothesis: delegation only attenuates, data cannot widen authority, mediation over effect contracts is sound, atomic reservations preserve shared limits under concurrency, and label-preserving composition loses no restriction across enforcement points. We map fifty-five recent systems onto the model, derive ten principles, present a reference architecture spanning on-device agents and inter-agent protocols, and define metrics and benchmark tasks. We specify the layer; we do not yet measure its deployed operation. The central claim is that authorization, not model alignment, is the control plane for agentic AI.
