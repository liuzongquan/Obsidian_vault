---
title: "Where and Why Search-Augmented LLMs Fail When Reasoning over Rapidly Evolving Knowledge"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25323"
tags: ["TREK", "搜索增强LLM", "知识更新"]
---

# Where and Why Search-Augmented LLMs Fail When Reasoning over Rapidly Evolving Knowledge

提出TREK诊断框架，发现搜索增强LLM主要瓶颈在检索后推理，冲突证据即使检索齐全仍会误导前沿模型。

[阅读原文](https://arxiv.org/abs/2610.25323)

## 内容

arXiv:2610.25323v1 Announce Type: new
Abstract: As the world changes, new information is published while older records remain online. This complicates reasoning for large language models (LLMs), which must retrieve evidence and resolve conflicts to determine which information remains valid. Existing evaluations treat information seeking as a black box, revealing little about where and why LLMs fail. To address this gap, we introduce TREK, a suite of three components: TREKTRACE is a plug-and-play framework that attributes failures to specific stages of retrieval and reasoning. We apply it to TREKBENCH-WILD, a meta-benchmark of real-world questions that require complex reasoning over rapidly evolving knowledge. Surprisingly, the main bottleneck is post-retrieval reasoning rather than retrieval: frontier models are often misled by conflicting evidence even after retrieving all the information needed to answer. To study this bottleneck, we build TREKBENCH-CTRL, a controlled benchmark with distractors spanning temporality, relevance, and trustworthiness, and show that benchmarks dominated by outdated distractors substantially underestimate task difficulty. Together, TREK provides a testbed for diagnosing and improving reasoning over rapidly evolving knowledge.
