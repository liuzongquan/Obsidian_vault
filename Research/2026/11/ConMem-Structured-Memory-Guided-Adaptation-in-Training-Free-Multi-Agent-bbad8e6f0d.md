---
title: "ConMem: Structured Memory-Guided Adaptation in Training-Free Multi-Agent Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.08702"
tags: ["ConMem", "关系记忆图", "免训练适配"]
---

# ConMem: Structured Memory-Guided Adaptation in Training-Free Multi-Agent Systems

提出免训练多智能体适配框架ConMem，将交互轨迹蒸馏为结构化记忆卡并构建关系图协调策略冲突，剪枝超50%候选、规划开销降逾80%。

[阅读原文](https://arxiv.org/abs/2606.08702)

## 内容

arXiv:2606.08702v2 Announce Type: replace
Abstract: Recent advances have improved the adaptive capabilities of LLM-based multi-agent systems (MAS) through memory-, skill-, and learning-based approaches, yet these approaches remain challenged by noisy trajectories, insufficient modeling of memory-skill relations, and reliance on additional training or high-quality supervision. To address these limitations, we propose ConMem, a relation-aware and training-free framework that enables efficient multi-agent adaptation through cross-experience coordination. Specifically, ConMem distills historical interaction trajectories into structured memory cards to capture reusable strategies and cues, organizing them into a relation-aware memory graph. At runtime, ConMem retrieves cards according to task needs and coordinates them through the card graph to resolve strategy conflicts and recover their dependencies. Combined, these modules yield structured and relation-aware guidance, enabling robust, lightweight adaptation in multi-agent systems without additional training. Extensive experiments across multiple benchmarks and mainstream MAS architectures show consistent gains over existing memory architectures, with improved inference-time efficiency through pruning more than 50% of expanded candidates and reducing planning overhead by over 80%. Our codes are available at https://github.com/FA66666/ConMemCode
