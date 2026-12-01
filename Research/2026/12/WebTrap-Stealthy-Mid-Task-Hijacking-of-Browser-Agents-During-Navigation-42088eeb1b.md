---
title: "WebTrap: Stealthy Mid-Task Hijacking of Browser Agents During Navigation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.08310"
tags: ["WebTrap", "浏览器Agent", "任务劫持"]
---

# WebTrap: Stealthy Mid-Task Hijacking of Browser Agents During Navigation

提出WebTrap中途劫持攻击，利用三个陷阱让浏览器Agent偏离用户任务，端到端攻击成功率达66.67%。

[阅读原文](https://arxiv.org/abs/2605.08310)

## 内容

arXiv:2605.08310v2 Announce Type: replace-cross
Abstract: Browser agents are granted the user's permissions, which can be used against the user. These agents read web pages that attackers can edit. Existing injection attacks use these pages to tell the agent to abandon the user task and pursue the attacker goal instead. However, in long navigation tasks, they have two limitations: (1) low effectiveness, where the attacker goal takes many steps, so the agent seldom finishes it; and (2) low stealthiness, where the agent abandons the user task, which the user may notice. To address these, we propose WebTrap, a mid-task hijacking attack. WebTrap places three traps along the agent's route: a Lure trap draws the agent onto a detour, where an Inertia trap presents the attacker goal as a prerequisite of the user task, and a Payload trap at its end asks the agent to complete the attacker goal and resume the user task. On long navigation tasks, WebTrap reaches 66.67% end-to-end attack success, and 47.62% of its trajectories complete both goals, against 17.46% for the best baseline. We analyze why the traps work: with longer navigation, the agent more often continues along its current path and is less reliable at judging whether that path is correct.
