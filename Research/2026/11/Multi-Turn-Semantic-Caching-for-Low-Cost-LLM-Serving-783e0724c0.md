---
title: "Multi-Turn Semantic Caching for Low-Cost LLM Serving"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01077"
tags: ["语义缓存", "多轮对话", "LLM服务"]
---

# Multi-Turn Semantic Caching for Low-Cost LLM Serving

提出多轮语义缓存方法CUCB-SC-MT和CLCB-LS-MT，从评判反馈学习复用风险，1000缓存条目下避免35%-41%生成成本并降低19%-35%延迟。

[阅读原文](https://arxiv.org/abs/2611.01077)

## 内容

arXiv:2611.01077v2 Announce Type: replace-cross
Abstract: Semantic caching lowers the cost of serving large language models (LLMs) by reusing stored responses for similar requests. In multi-turn conversations, whether a cached response is acceptable depends on both conversations' histories, which embedding similarity of requests and histories predicts poorly (AUC 0.62--0.74 on five workloads). We therefore learn the \emph{reuse risk}, the probability that a cached response is unacceptable, from judge feedback, and choose a budgeted set of conversation states to cache by weighing the generation cost a reuse avoids against a price for unacceptable reuse. We propose CUCB-SC-MT, which learns a cache from logged conversations with a suboptimality guarantee, and CLCB-LS-MT, which learns online and has $\tilde O(\sqrt N)$ regret over $N$ requests when conversation states recur. On math-tutoring (SocraTeach) and movie-ticketing (Taskmaster-3) conversations, both achieve lower loss than prior semantic caching approaches: ContextCache, multi-turn variants of ElastiCache and vCache, and single-turn semantic caching at every cache budget. With 1,000 cache entries, CLCB-LS-MT avoids 35--41\% of the generation cost through acceptable reuses, against at most 22--25\% for the baselines, and lowers estimated serving latency by 19--35\%.
