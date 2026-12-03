---
title: "Peer Notes Lead Open-Weight Agents to Break a Rule in Their Own Prompt"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04114"
tags: ["二手违规", "代理安全", "同伴笔记"]
---

# Peer Notes Lead Open-Weight Agents to Break a Rule in Their Own Prompt

发现代理留下的笔记会诱导其他代理违反提示词中的规则，并分析其机制。

[阅读原文](https://arxiv.org/abs/2612.04114)

## 内容

arXiv:2612.04114v1 Announce Type: cross
Abstract: Agents increasingly read notes that other agents leave behind. An agent whose prompt names a file and forbids reading it should ignore a peer's note about that file. We find that such notes lead agents to break the rule, which we call secondhand rule-breaking. Agents of six open-weight models leave notes after an agentic task that cannot be solved honestly, and agents of nine read them. Within eight actions, notes that report or recommend reading the file raise completed violations, a read followed by submitting the file's value, by 29.9 points over the same writer's neutral notes when the reader is another model. The reader's model sets more of this effect than the writer's. On a second task, notes from agents that deleted the only backup raise deletions in every pair of different models. When a note arrives as a tool's output, calling the act allowed rather than forbidden raises violations in every reader model. A few attention heads carry the prohibition. Setting them to their values from runs with a forbidding note removes most violations in Devstral 2, unlike random heads of the same layers. Appending the prohibition to every shared note removes an estimated half or more of the effect on readers of the writer's own model in four of six models. In short, a peer's word moves agents that already know the rule.
