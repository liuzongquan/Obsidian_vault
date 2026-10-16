---
title: "RAG4Tickets: AI-Powered Ticket Resolution via Retrieval-Augmented Generation on JIRA and GitHub Data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2510.08667"
tags: ["RAG4Tickets", "JIRA", "工单解决"]
---

# RAG4Tickets: AI-Powered Ticket Resolution via Retrieval-Augmented Generation on JIRA and GitHub Data

提出RAG框架整合JIRA与GitHub数据，为工单解决提供检索式建议，提升准确率与知识复用。

[阅读原文](https://arxiv.org/abs/2510.08667)

## 内容

arXiv:2510.08667v3 Announce Type: replace-cross
Abstract: Modern software teams frequently encounter delays in resolving recurring or related issues due to fragmented knowledge scattered across JIRA tickets, developer discussions, and GitHub pull requests (PRs). To address this challenge, we propose a Retrieval-Augmented Generation (RAG) framework that integrates Sentence-Transformers for semantic embeddings with FAISS-based vector search to deliver context-aware ticket resolution recommendations. The approach embeds historical JIRA tickets, user comments, and linked PR metadata to retrieve semantically similar past cases, which are then synthesized by a Large Language Model (LLM) into grounded and explainable resolution suggestions. The framework contributes a unified pipeline linking JIRA and GitHub data, an embedding and FAISS indexing strategy for heterogeneous software artifacts, and a resolution generation module guided by retrieved evidence. Experimental evaluation using precision, recall, resolution time reduction, and developer acceptance metrics shows that the proposed system significantly improves resolution accuracy, fix quality, and knowledge reuse in modern DevOps environments.
