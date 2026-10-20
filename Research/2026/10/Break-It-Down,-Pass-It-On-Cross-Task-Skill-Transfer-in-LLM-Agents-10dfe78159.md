---
title: "Break It Down, Pass It On: Cross-Task Skill Transfer in LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.20274"
tags: ["技能迁移", "子任务技能", "LLM智能体"]
---

# Break It Down, Pass It On: Cross-Task Skill Transfer in LLM Agents

受控比较任务级与子任务级、文本与代码形式的技能归纳，发现子任务级与文本技能迁移更好，并提出技能效用分数作为诊断指标。

[阅读原文](https://arxiv.org/abs/2608.20274)

## 内容

arXiv:2608.20274v2 Announce Type: replace
Abstract: Large language model (LLM) agents can induce skills from completed tasks and reuse them later to grow more capable with experience. In practice, induced skills may transfer unreliably and can even harm the agent that retrieves them. When agent-induced skills transfer reliably across tasks remains an open question. We conduct a comprehensive and controlled study of how the way skills are induced shapes their transfer across tasks. Specifically, we compare task-level with subtask-level skill induction and text with code skill formats, the two axes along which existing methods differ. Task-level skills mostly reduce the agent's performance below its no-memory baseline while subtask-level skills raise it above on average, and text skills transfer better than code skills. To further understand our findings, we examine two complementary properties of the induced skills: specificity, which measures how closely a skill matches real tasks, and abstractness, which measures how evenly its relevance spreads across tasks. Neither property alone predicts task success, but their combined effect does, which we propose as a skill utility score. The score correlates consistently with task success when skills are transferred, and subtask-level and text skills score higher. Computing skill utility only needs the skills and task descriptions, so our score serves as a lightweight diagnostic of a skill memory for practitioners.
