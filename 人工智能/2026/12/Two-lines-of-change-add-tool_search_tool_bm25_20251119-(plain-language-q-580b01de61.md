---
title: "Two lines of change: add tool_search_tool_bm25_20251119 (plain language queries) or the regex varian..."
source: "Ado(@adocomplete)"
category: "人工智能"
score: 76
published: "2026-12-05T06:50:08+08:00"
link: "https://x.com/adocomplete/status/2128985231051120656"
tags: ["tool_search", "defer_loading", "省85% token"]
---

# Two lines of change: add tool_search_tool_bm25_20251119 (plain language queries) or the regex varian...

介绍Claude工具搜索工具：标记defer_loading可让5个MCP服务定义token消耗降低逾85%。

[阅读原文](https://x.com/adocomplete/status/2128985231051120656)

## 内容

Two lines of change: add tool\_search\_tool\_bm25\_20251119 (plain language queries) or the regex variant, then set defer\_loading: true on everything you rarely use.  
  
Claude's context starts with just the search tool. It searches names, descriptions and argument names, and the API expands up to 5 matches in place by default. Per the docs, a typical five server MCP setup burns about 55k tokens on definitions before any work, and search usually cuts that by over 85 percent. Selection stays sharp too, since accuracy drops past 30 to 50 loaded tools.

💬1🔄0❤️0👀410📊1
