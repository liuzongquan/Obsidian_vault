---
title: "STUN-Bench: Truly Unseen Tools for Evaluating Shared Tool Experience"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30034"
tags: ["STUN-Bench", "工具路由", "经验共享"]
---

# STUN-Bench: Truly Unseen Tools for Evaluating Shared Tool Experience

发布STUN-Bench，其经验池不含172个留出工具的任何标注，发现共享经验会挤占未见工具，Jina-v2下路由准确率从0.534降至0.278。

[阅读原文](https://arxiv.org/abs/2611.30034)

## 内容

arXiv:2611.30034v1 Announce Type: cross
Abstract: A tool router retrieves a few candidate tools per request and lets a language model choose. Methods that share experience across organizations add past requests about each tool to what the router retrieves. StableToolBench calls some of its test groups tests on "unseen" tools, yet the ToolBench instruction pool, which retrievers and experience-sharing methods learn from, contains every test query and labels every gold tool of the two single-tool groups among them. We release STUN-Bench (StableToolBench, Truly UNseen), a split whose experience pool has no item that labels or names 172 held-out tools. Unseen here means absent from shared experience and retriever training data, not from pretraining. On the split we find crowding: experience pooled from five simulated clients, added to an index of tool descriptions, outranks the descriptions of tools no client has used, which then often drop out of the candidate list. Under the Jina-v2 retriever, routing accuracy on held-out tools falls from 0.534 to 0.278. Retrievers trained for tool retrieval lose much less, and keeping experience in a separate index recovers most of the loss under Jina-v2. The split also reverses a conclusion: with every test tool labeled in the pool and our default leak filter applied, shared experience beats descriptions alone; on STUN-Bench it falls below them. The split, leak filter and evaluation harness are available at https://github.com//STUN-Bench.
