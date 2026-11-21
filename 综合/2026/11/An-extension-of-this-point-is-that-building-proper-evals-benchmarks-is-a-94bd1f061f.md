---
title: "An extension of this point is that building proper evals/benchmarks is a universally useful skill, a..."
source: "Jerry Liu(@jerryjliu0)"
category: "综合"
score: 74
published: "2026-11-22T02:28:22+08:00"
link: "https://x.com/jerryjliu0/status/2124208311692329221"
tags: ["ParseBench-2", "评测基准", "文档解析"]
---

# An extension of this point is that building proper evals/benchmarks is a universally useful skill, a...

LlamaIndex的Jerry Liu称评测基准建设是企业ROI核心，ParseBench-2用330种扰动校验评分合理性。

[阅读原文](https://x.com/jerryjliu0/status/2124208311692329221)

## 内容

An extension of this point is that building proper evals/benchmarks is a universally useful skill, and the core necessary ingredient for enterprise ROI.  
  
The hardest part is defining what 'good' looks like for any task and how to measure it. Afterwards, the implementation is easy.   
  
Building good benchmarks is not easy, and many public benchmarks have imperfections in the task setup, environment, metrics, and annotations that could be revised.  
  
The best way for us to contribute to the broader community here is to build benchmarks completely in the open. We want to build an open set of tools around document parsing and document work that anyone can analyze and adapt to their needs.

![LlamaIndex 🦙](https://pbs.twimg.com/profile_images/1967920417760251904/0ytfduMQ_normal.png)

LlamaIndex 🦙@llama\_index

ParseBench has been cited by NVIDIA, Cohere and Perplexity. It still isn’t a perfect benchmark.  
  
Part of getting closer meant owning where ParseBench-1 got things wrong. On one McDonald’s financial statement, it scored a parser that broke a dollar amount above one that got every number right.  
  
So for ParseBench-2, we changed how we build the metric. We decide how much each kind of error should matter first, then test and tune the scoring until it agrees.  
  
→ 330 perturbation types to check that scores move by the right amount  
→ 4,317 pages across six dimensions, now including forms  
→ Full reference tables for all 1,025 charts  
→ A Metric Lab to set scoring priorities for your own workload  
  
There’s still more to do, and we wanted to be open about that too.  
  
Read more about how we’re building toward a perfect document parsing benchmark in the reply below.

![Tweet Image](https://pbs.twimg.com/media/HXgQEfBWMAEuIWN.jpg)

[🔗 View Quoted Tweet](https://x.com/llama_index/status/2123464897656705295)

💬0🔄0❤️0👀112
