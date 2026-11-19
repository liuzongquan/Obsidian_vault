---
title: "Building a great benchmark is challenging, building a perfect benchmark is near impossible. This esp..."
source: "Jerry Liu(@jerryjliu0)"
category: "综合"
score: 78
published: "2026-11-20T01:34:16+08:00"
link: "https://x.com/jerryjliu0/status/2123469922034667791"
tags: ["ParseBench-2", "文档解析", "评测基准"]
---

# Building a great benchmark is challenging, building a perfect benchmark is near impossible. This esp...

LlamaIndex CEO撰文阐述文档解析基准的六项设计标准，并介绍ParseBench-2的多维指标设计。

[阅读原文](https://x.com/jerryjliu0/status/2123469922034667791)

## 内容

Building a great benchmark is challenging, building a perfect benchmark is near impossible. This especially holds true in the world of document parsing.  
  
I wrote a blog post that details the core design criteria needed for a document parsing benchmark, and the historical attempts to get there - from those based on static deterministic metrics to LLM as a judge approaches.  
  
Building a “great” benchmark requires at least the following:  
1. Representative data  
2. Granularity  
3. Quantifiable  
4. Repeatable  
5. Controllable  
6. Aligned with human judgment  
  
Existing benchmarks based on deterministic metrics are oftentimes granular/repeatable, but not controllable or aligned with human judgment. Those based on LLM as a judge are not granular, quantifiable, repeatable, and can obscure how human judgment is encoded.  
  
Last week we launched ParseBench-2 in an attempt to tackle all of these dimensions. It contains a taxonomy of metrics across 6 dimensions (tables, charts, layout, formatting, text, and forms) that precisely measure document parsing failures and quantifies their impact. It’s certainly not perfect, but does make an honest attempt towards advancing every design criteria. It’s also designed to be customizable by the user (see our metric lab!)  
  
We’re rapidly shipping new iterations of this benchmark to improve annotations, metric quality, and customizability. If you do check it out, would love to hear your thoughts.  
  
Blog: [llamaindex.ai/blog/building-…](https://www.llamaindex.ai/blog/building-toward-a-perfect-document-parsing-benchmark)  
  
ParseBench-2: [parsebench.ai](https://www.parsebench.ai/)

![Tweet Image](https://pbs.twimg.com/media/HXgUgoMa8AAdSDV.jpg)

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

💬10🔄0❤️5👀665📊9
