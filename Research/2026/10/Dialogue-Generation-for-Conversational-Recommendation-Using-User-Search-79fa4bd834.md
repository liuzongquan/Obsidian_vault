---
title: "Dialogue Generation for Conversational Recommendation Using User Search Interactions and Knowledge Graphs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25182"
tags: ["SearCl", "对话推荐", "知识图谱"]
---

# Dialogue Generation for Conversational Recommendation Using User Search Interactions and Knowledge Graphs

提出SearCl利用用户搜索点击自动生成推荐对话，生成3538段对话质量高于现有基准。

[阅读原文](https://arxiv.org/abs/2610.25182)

## 内容

arXiv:2610.25182v1 Announce Type: cross
Abstract: Large-scale conversational recommendation datasets typically require manual dialogue construction or annotation. We propose SearCl, which automatically generates conversational recommendation dialogues grounded in user search and click behaviors. SearCl segments user interactions into query sessions and derives each recommendation target from content selected after a search query. A configurable probabilistic state machine controls the dialogue flow, while two LLM agents acting as the seeker and recommender generate utterances according to turn-level constraints. To support recommendation, the recommender is provided with knowledge graphs constructed from metadata about the content items used in each dialogue, capturing their attributes and relationships. Using SearCl, we generate 3,538 dialogues from content search and click interaction data, covering 1,731 unique target items. Under an LLM-as-a-judge protocol, the resulting dialogues achieve higher quality scores than dialogues from existing benchmarks. These results demonstrate that SearCl enables controllable and knowledge-grounded dataset construction without human annotations.
