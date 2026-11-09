---
title: "Cloudflare Fundamentals - Markdown for Agents analytics and tracing"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 65
published: "2026-11-09T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-11-09-markdown-for-agents-observability/"
tags: ["Markdown for Agents", "转化分析", "Tracing"]
---

# Cloudflare Fundamentals - Markdown for Agents analytics and tracing

Cloudflare Markdown for Agents正式可用，新增转化分析、日志、Playground与GraphQL分析接口。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-11-09-markdown-for-agents-observability/)

## 内容

[Markdown for Agents](https://developers.cloudflare.com/fundamentals/reference/markdown-for-agents/) is generally available, with new tools to monitor conversions and investigate partial or failed output.

In the Cloudflare dashboard, select your zone and go to **Agent Readiness** > **Markdown for Agents**:

* **Analytics** shows conversion outcomes, estimated token reduction, top converted pages, top user agents, failure reasons, content limits, and pages with partial or failed conversions.
* **Logs** provides sampled conversion events with outcome, failure reason, and content-limit filters.
* **Playground** requests Markdown for a page on your zone and compares it with HTML. Inspect the Markdown, preview, response headers, and estimated token reduction.

![Markdown for Agents dashboard showing conversion totals, full conversion rate, estimated token reduction, and conversions over time.](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=1994,height=1630,format=webp/_astro/markdown-for-agents-analytics.wcnfC5mw.png)

The [GraphQL Analytics API](https://developers.cloudflare.com/fundamentals/reference/markdown-for-agents/#graphql-analytics-api) exposes the same analytics through `markdownForAgentsAdaptiveGroups` at zone and account scope. Query conversion totals, outcomes, estimated token savings, and page diagnostics over the last seven days. Counts are sample-weighted estimates. Token savings use byte-based estimates from full conversions, not tokenizer counts.

[Cloudflare Traces](https://developers.cloudflare.com/fundamentals/reference/markdown-for-agents/#cloudflare-traces) includes a `markdown_conversion` span for sampled streaming conversions. Inspect conversion outcomes, input and output bytes, converter CPU time, and content-limit flags alongside the rest of the request timeline.

For details and a GraphQL query example, refer to the [Markdown for Agents documentation](https://developers.cloudflare.com/fundamentals/reference/markdown-for-agents/).
