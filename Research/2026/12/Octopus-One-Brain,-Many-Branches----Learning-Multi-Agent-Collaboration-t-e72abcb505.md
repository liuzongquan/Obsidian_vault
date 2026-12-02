---
title: "Octopus: One Brain, Many Branches -- Learning Multi-Agent Collaboration through Shared KV Memory"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06956"
tags: ["Octopus", "共享KV", "多智能体"]
---

# Octopus: One Brain, Many Branches -- Learning Multi-Agent Collaboration through Shared KV Memory

Octopus让单模型以共享KV记忆的分支树运行，支持fork/rewind/read并用DAG-GRPO训练，4B模型BrowseComp-Plus达48.3%。

[阅读原文](https://arxiv.org/abs/2611.06956)

## 内容

arXiv:2611.06956v3 Announce Type: replace-cross
Abstract: A long task asks a model to manage its working memory: what to hand off, what to forget, and what to consult. Current agents make these decisions for the model, with rules that compact its context and hierarchies in which each agent sees only what it was handed. We present Octopus, a runtime and a training method that let the model make them itself. Octopus runs one model as a tree of branches over shared KV memory and gives it three operations: a fork hands work to a branch that starts from its parent's state, a rewind forgets a dead end, and a read consults another branch by mounting its memory into attention layers only. On hybrid recurrent-attention models this keeps the reader on its own task, where pasting the same work as text sends most of its following turns astray. DAG-GRPO trains the use of the three operations from outcome rewards alone, treating the whole tree as one sample. On BrowseComp-Plus, a 4B model trained this way reaches 48.3%, the accuracy of OpenAI o3, and outperforms a single agent trained the same way with a window four times as long. It learns all three operations without a reward that names any of them. A 27B model reaches 64.9% with the same operations and no training.
