---
title: "Interesting paper from Meta showing how to build coding evals from your own codebase.\n\n(bookmark it)..."
source: "elvis(@omarsar0)"
category: "综合"
score: 80
published: "2026-11-20T21:15:03+08:00"
link: "https://x.com/omarsar0/status/2123767076745818281"
tags: ["Benchmark Factory", "Meta", "编码评测"]
---

# Interesting paper from Meta showing how to build coding evals from your own codebase.

(bookmark it)...

Meta论文提出Benchmark Factory，用agent循环从内部代码变更自动构建编码评测，并做无人工标注的质量校验。

[阅读原文](https://x.com/omarsar0/status/2123767076745818281)

## 内容

Interesting paper from Meta showing how to build coding evals from your own codebase.  
  
(bookmark it)  
  
Good benchmarks are hard to create, but using this method with agents looks promising.  
  
They propose Benchmark Factory, an agent loop that turns merged internal code changes into benchmarks. It writes the query that selects tasks, runs models of known relative strength, and repairs the benchmark until it passes a set of quality checks. These checks need no per-task human labels.  
  
To make sure the checks catch bad benchmarks, the authors fed them bad benchmarks on purpose. A benchmark that was far too easy got rejected. So did benchmarks with five different kinds of broken grading. When they scrambled which model was which, a bad benchmark slipped through at most 1.4% of the time.  
  
On configurations never used to build them, the benchmarks ranked Claude Opus 4.7 at high effort above low effort (60.6% vs 54.4%) and GPT-5.5 above GPT-5.4 (65.8% vs 60.5%). 9 of 10 per-team comparisons agreed.  
  
[arxiv.org/abs/2611.18890](https://arxiv.org/abs/2611.18890)  
  
Chat with Paper: [academy.dair.ai/papers/benchma…](https://academy.dair.ai/papers/benchmark-factory-agentic-benchmark-creation-via-dataset-curation-and-label-free-2611.18890)

![Tweet Image](https://pbs.twimg.com/media/HXki5nNbwAAg7eQ.png)

💬2🔄0❤️3👀786📊3
