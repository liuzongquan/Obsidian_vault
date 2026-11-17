---
title: "Presentation: Scaling LLM-Based Ranking Systems for Latency-Critical Search & Recommendation Workloads"
source: "Infoq"
category: "News"
score: 78
published: "2026-11-17T19:00:00+08:00"
link: "https://www.infoq.com/presentations/scale-llm-ranking-systems-linkedin/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
tags: ["LinkedIn", "LLM排序", "P99延迟"]
---

# Presentation: Scaling LLM-Based Ranking Systems for Latency-Critical Search & Recommendation Workloads

LinkedIn分享在严格P99延迟下生产化LLM排序系统，含7B模型蒸馏至400M与上下文压缩实践。

[阅读原文](https://www.infoq.com/presentations/scale-llm-ranking-systems-linkedin/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

## 内容

![](https://res.infoq.com/presentations/scale-llm-ranking-systems-linkedin/en/mediumimage/SundaraRamanRamachandran-medium-1793279019345.jpeg)

Sundara Raman Ramachandran shares how LinkedIn productionizes LLM ranking under strict P99 latency SLAs. He discusses distilling a 7B model down to 400M parameters, compressing job contexts into single-token embeddings for a 10x throughput leap, and eliminating hidden system bottlenecks - from custom flash attention masks to Python GIL workarounds, gc.freeze, and non-blocking CUDA memory copies.

*By Sundara Raman Ramachandran*
