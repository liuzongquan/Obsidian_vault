---
title: "Agentic Neural Architecture Search"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.07984"
tags: ["AgentNAS", "架构搜索", "LLM设计"]
---

# Agentic Neural Architecture Search

AgentNAS由LLM设计种子架构并切分模块槽位，再由NAS搜索，在17个任务中的11个超越基线。

[阅读原文](https://arxiv.org/abs/2607.07984)

## 内容

arXiv:2607.07984v2 Announce Type: replace
Abstract: Neural architecture search (NAS) methods have grown increasingly efficient, but they still operate within manually designed search spaces that require domain expertise and must be rebuilt for each new task. Large language models (LLMs) can write architectures in an open-ended code space, yet it is unclear how the work should be divided between LLM-driven design and NAS-driven search. We propose a way to combine the two. An LLM first designs a seed architecture and then decomposes it into a slotted architecture: a scaffold with named, interchangeable module slots that defines a bounded, task-specific search space, which a conventional NAS algorithm then explores without any manual engineering. We implement this in AgentNAS, a three-phase pipeline whose phases can be evaluated separately. On 17 tasks from NAS-Bench-360 and Unseen NAS, covering classification, dense regression, segmentation, and multi-label tagging, AgentNAS outperforms published baselines, including task-specific expert designs, on 11 tasks. Extensive ablation studies show that LLMs find strong architectures quickly but soon plateau, and that switching to NAS at this point yields further gains, indicating that the two approaches are complementary. Experiments with five LLMs show that seed architecture design is effective across all of them, whereas constructing a usable search space requires a minimum level of model capability. Our code is available at https://github.com/alroimfebruary/AgentNAS.
