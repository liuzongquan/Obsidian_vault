---
title: "AMU:Admission and Memory Update for Personalized Conversations---Structured Memory with SLM Guided Control"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.36976"
tags: ["AMU", "个性化记忆", "记忆写入"]
---

# AMU:Admission and Memory Update for Personalized Conversations---Structured Memory with SLM Guided Control

提出AMU结构化记忆写入框架，用小模型引导准入与更新，保持记忆更干净可检索。

[阅读原文](https://arxiv.org/abs/2609.36976)

## 内容

arXiv:2609.36976v2 Announce Type: replace
Abstract: Large language models (LLMs) have become the foundation of personalized assistants, but maintaining persistent user memory across long-term interactions remains challenging. Existing memory systems often focus on storage, retrieval, or consolidation, while memory writing remains less controlled: transient requests, duplicate statements, and outdated user states may enter memory and later be retrieved for personalization. In this paper, we present AMU: Admission and Memory Update for Personalized Conversations, an SLM-guided (Small language model guided) structured framework for writing-time memory control. AMU uses structured memory filtering to decide what should enter memory and SLM-guided storage management to determine whether an admitted record should be stored separately, discarded as a duplicate, or fused as an update. We evaluate AMU in a controlled memory writing and retrieval setting. Experimental results show that AMU maintains cleaner and more retrievable personalized memories.
