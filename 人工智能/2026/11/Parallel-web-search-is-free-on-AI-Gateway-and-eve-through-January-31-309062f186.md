---
title: "Parallel web search is free on AI Gateway and eve through January 31"
source: "Vercel News"
category: "人工智能"
score: 72
published: "2026-11-18T13:00:00+08:00"
link: "https://vercel.com/changelog/parallel-web-search-is-free-on-ai-gateway-and-eve-through-january-31"
tags: ["Parallel", "AI Gateway", "免费搜索"]
---

# Parallel web search is free on AI Gateway and eve through January 31

Vercel宣布Parallel快速网页搜索在AI Gateway和eve中免费至2027年1月31日，并成为eve默认搜索。

[阅读原文](https://vercel.com/changelog/parallel-web-search-is-free-on-ai-gateway-and-eve-through-january-31)

## 内容

[Parallel](https://vercel.com/ai-gateway/models/parallel/search) web search in fast mode is now free on [AI Gateway](https://vercel.com/ai-gateway) through January 31, 2027, and Parallel is now the default web search for [eve](https://vercel.com/eve) agents.

The tool works with any AI Gateway model, with no separate Parallel API key. Parallel finds relevant web pages and returns links with short excerpts. You can filter results by website or publication date.

In eve, the built-in `web_search` tool uses Parallel fast mode automatically when the model is served through AI Gateway. See the [eve documentation](https://eve.dev/docs/concepts/built-in-tools#web_search) for other search configurations.

To use Parallel fast mode with the AI SDK, add `gateway.tools.parallelSearch({ mode: 'fast' })` to your tools:

The offer covers fast mode only, with [Zero Data Retention](https://vercel.com/docs/ai-gateway/security-and-compliance/zdr) enabled by default. Other modes are billed at standard pricing.

Learn more in the [web search documentation](https://vercel.com/docs/ai-gateway/models-and-providers/web-search).

[Read more](https://vercel.com/changelog/parallel-web-search-is-free-on-ai-gateway-and-eve-through-january-31)
