---
title: "ForeSeek: Foresight-Driven Reasoning for Long-Form Video Understanding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26024"
tags: ["ForeSeek", "长视频理解", "MLLM"]
---

# ForeSeek: Foresight-Driven Reasoning for Long-Form Video Understanding

提出ForeSeek前瞻驱动视频智能体，将检索转为预测式探索，在五个长视频基准上减少2.5至4.4倍帧观察。

[阅读原文](https://arxiv.org/abs/2611.26024)

## 内容

arXiv:2611.26024v1 Announce Type: new
Abstract: Long-form video understanding, as a fundamental yet crucial vision task, is being revolutionized by multimodal large language model (MLLM)-based video agents. However, the retrieval-driven nature inherent to these agents creates a significant bottleneck, forcing them to reactively fetch clips based on local saliency without a global temporal plan. To address this, we present ForeSeek, a foresight-driven video agent that transforms long-video reasoning from reactive retrieval into predictive exploration. Rather than blindly probing the timeline, ForeSeek forms visually grounded expectations over unseen temporal regions, verifies them through targeted observations, and continuously refines its search based on emerging evidence, where failed expectations serve as informative signals for principled backtracking. Furthermore, we develop a two-stage training framework that equips MLLMs with foresight-guided reasoning and efficient decision making. Extensive experiments on five long-video benchmarks demonstrate that ForeSeek consistently improves the efficiency--accuracy trade-off of long-video reasoning, achieving competitive or superior accuracy while observing $2.5$--$4.4\times$ fewer frames than the strongest search-based agent. Code is available at https://github.com/harry0021/ForeSeek
