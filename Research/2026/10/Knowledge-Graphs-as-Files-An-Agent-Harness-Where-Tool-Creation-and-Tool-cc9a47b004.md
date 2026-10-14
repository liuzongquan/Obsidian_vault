---
title: "Knowledge Graphs as Files: An Agent Harness Where Tool Creation and Tool Use Co-Evolve"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18616"
tags: ["DKGI", "知识图谱文件", "工具共创"]
---

# Knowledge Graphs as Files: An Agent Harness Where Tool Creation and Tool Use Co-Evolve

提出DKGI，让LLM Agent直接在完整节点与边文件上编写图访问工具，训练-free在三个领域知识图谱上比最强基线至少高6.7个Hit@1点。

[阅读原文](https://arxiv.org/abs/2610.18616)

## 内容

arXiv:2610.18616v1 Announce Type: cross
Abstract: Searching text-rich knowledge graphs requires following relations while examining textual evidence. Predefined graph interfaces constrain what evidence agents can access, even when they write code to combine tool calls or process retrieved subgraphs. We propose direct knowledge graph interaction (DKGI), a harness in which language model agents create graph access tools directly over complete node and edge files. The agent writes Python code to follow relations, combine node sets, and select textual evidence, interleaving execution with shell search and file inspection. This lets agents process large node sets in bulk while returning selected text for the model to assess. Execution feedback guides tool creation and revision, while the evolving tools determine what evidence the agent gathers next. On benchmark datasets spanning three domains, training-free DKGI exceeds the strongest published baseline by at least 6.7 Hit@1 points on every graph, even with a minimal harness. Controlled ablations show the benefits of multi-turn programming over shell-only access and predefined graph tools, while trajectories show agents revising code to extend searches or address errors. These findings highlight the value of allowing tool creation and tool use to co-evolve during graph search. Our code and data are available at https://github.com/leopoldwhite/DKGI.
