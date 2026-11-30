---
title: "VGR-Searcher: Enhancing Visually Grounded Reasoning for Multimodal Search Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35691"
tags: ["VGR-Searcher", "多模态搜索", "视觉线索"]
---

# VGR-Searcher: Enhancing Visually Grounded Reasoning for Multimodal Search Agents

论文设计需连续解析视觉线索的数据合成流程并训练9B多模态搜索Agent VGR-Searcher，在十个视觉搜索基准领先，BrowseComp-V3高出14.7个百分点。

[阅读原文](https://arxiv.org/abs/2611.35691)

## 内容

arXiv:2611.35691v1 Announce Type: new
Abstract: With recent advances in training data synthesis, multimodal deep search agents can integrate interleaved textual and visual evidence to guide subsequent searches and answer complex questions. Yet many questions in existing training datasets require little further visual reasoning once the agent identifies the entity depicted in the image. To encourage visual evidence gathering and multimodal reasoning, we introduce a novel data synthesis pipeline for questions that require agents to continuously resolve visual clues across successive searches. Specifically, we compare semantically related images to construct visual clues that distinguish the target image from plausible alternatives. To follow the clue, the agent must conduct close visual inspection and identify further search and reasoning directions. To increase the complexity of the reasoning paths, we further construct questions with complementary reasoning chains so that each chain alone leaves several plausible answers, while their combination uniquely determines the answer. Together, these mechanisms encourage close visual inspection and evidence integration across multiple searches. We use these questions to train a 9B multimodal search agent, VGR-Searcher, through supervised fine-tuning on teacher demonstrations followed by reinforcement learning. VGR-Searcher outperforms prior specialized search agents on all ten visual search benchmarks, with a substantial lead of 14.7 percentage points on BrowseComp-V$^3$. We will release the full stack of data construction and model training to support reproducible research on multimodal agentic search.
