---
title: "PluginRSI: Recursive Improvement of Agent Harnesses with Reusable Plugins"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.32423"
tags: ["PluginRSI", "智能体框架", "插件复用"]
---

# PluginRSI: Recursive Improvement of Agent Harnesses with Reusable Plugins

提出PluginRSI将智能体harness拆为原子插件独立演化并累积到共享库，在软件工程、命令行与问答任务上优于现有harness优化方法。

[阅读原文](https://arxiv.org/abs/2609.32423)

## 内容

arXiv:2609.32423v2 Announce Type: replace
Abstract: The harness surrounding a language model is a central determinant of agent performance. Recent methods optimize harnesses by searching over complete programs, where individual mechanisms are difficult to isolate and reuse. We introduce PluginRSI, which represents a harness as a composition of atomized plugins and organizes harness evolution around these plugins. Individual plugins are improved independently and accumulated in a shared library, then recombined into new harnesses at each iteration. PluginRSI improves over existing harness optimization methods across software engineering, command-line interaction, and question-answering tasks. The resulting harnesses retain their advantage when transferred to other solver models without further optimization. The evolved plugin library accelerates subsequent optimization from the initial harness, which helps faster and higher convergence on unseen tasks. These results show that accumulating reusable mechanisms provides an effective basis for continued harness improvement.
