---
title: "PROVISO: Provenance-Informed Action Selection for Secure LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27115"
tags: ["PROVISO", "来源溯源", "智能体安全"]
---

# PROVISO: Provenance-Informed Action Selection for Secure LLM Agents

PROVISO依据来源类型化记忆在执行前选择动作，SkillsBench F1提升13.84点。

[阅读原文](https://arxiv.org/abs/2610.27115)

## 内容

arXiv:2610.27115v1 Announce Type: new
Abstract: LLM agents act on the external world through tools and third-party skills, so a single executed action can cause irreversible harm. Existing defenses judge a proposed action without tracking whether its content comes from the user or from external sources such as tool outputs, and they judge it in isolation rather than against an available alternative, which forces a trade-off between security and utility. We present PROVISO, a controller that decides which action to commit after the agent proposes an action and before it is executed. PROVISO encodes trusted observations, external observations, the proposed action, and an alternative into provenance-typed memory, relates them through role-specific queries, and commits the action with the highest calibrated value learned from outcomes. On four agent security tasks spanning the agent lifecycle, no baseline exceeds PROVISO in both security and utility. PROVISO improves F1 over the strongest baseline by 13.84 points on SkillsBench and by 7.07 points on ToolSafe, and it reaches 88-99 F1 on three additional skill detection benchmarks.
