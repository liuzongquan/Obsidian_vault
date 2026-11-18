---
title: "Context Has a Price: Adding and Removing Context for LLM Coding Agents under Prefix Caching"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22238"
tags: ["前缀缓存", "上下文管理", "编码Agent"]
---

# Context Has a Price: Adding and Removing Context for LLM Coding Agents under Prefix Caching

论文基于两万余次运行指出检索代码可使读取命令减少18-34%，但在缓存折扣下成本反增33-42%。

[阅读原文](https://arxiv.org/abs/2611.22238)

## 内容

arXiv:2611.22238v1 Announce Type: new
Abstract: Coding agents repeatedly send their conversation history to a language model. Adding useful code may reduce search, while removing old tool outputs may shorten later prompts. But do these changes reduce the cost of solving a task? We study this as a measurement problem in more than 20,000 runs of open models on SWE-bench Verified, SWE-bench and Loc-Bench. We account separately for uncached input, cached input and output tokens. Three findings emerge. First, in our main evidence-package experiments, retrieved code reduces read and search commands by 18--34%, but increases cost by 33--42% when cached input costs one tenth of uncached input, without a measurable improvement in resolution. Second, removing old observations can either save money or increase cost: the same approach saves 19--36% without a cache discount but increases cost by 38--116% with a tenth-price cache. Third, shorter prompts do not guarantee cheaper runs because agents may respond by taking more steps. We also find that concurrent experiments can share cached prefixes and distort cost comparisons. These results show why context-management methods should be evaluated using both token prices and the agent's subsequent behavior.
