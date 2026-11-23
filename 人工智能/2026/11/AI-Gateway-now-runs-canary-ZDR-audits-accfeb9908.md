---
title: "AI Gateway now runs canary ZDR audits"
source: "Vercel News"
category: "人工智能"
score: 72
published: "2026-11-23T14:19:00+08:00"
link: "https://vercel.com/changelog/ai-gateway-now-runs-canary-zdr-audits"
tags: ["AI Gateway", "ZDR 金丝雀审计", "数据留存"]
---

# AI Gateway now runs canary ZDR audits

Vercel AI Gateway 新增金丝雀审计，用唯一 URL 探针检测推理供应商是否在推理路径外读取提示内容。

[阅读原文](https://vercel.com/changelog/ai-gateway-now-runs-canary-zdr-audits)

## 内容

[AI Gateway](https://vercel.com/ai-gateway) now runs canary audits against inference providers to detect when prompt content is read outside the inference path.

Contractual Zero Data Retention (ZDR) agreements and point-in-time security audits establish how a provider should handle your data, but production infrastructure changes continuously. Canary audits add a detection layer on top.

Each canary audit run:

1. Mints unique URLs that exist nowhere else, each mapped privately to a specific provider, model, and audit run.
2. Sends prompts containing those URLs through the normal inference path, with ZDR requested for covered providers and non-ZDR pairs included as positive controls.
3. Watches for traffic. A ZDR provider should never retain, inspect, or crawl prompt content, so a canary URL should never receive a request.
4. Records any request to a canary URL, identifying the provider, model, and run for investigation.

Canary audits complement contractual ZDR agreements and [independent audits](https://vercel.com/blog/independently-verified-zero-data-retention-on-ai-gateway) rather than replacing them.

Read more about AI Gateway security and compliance measures in the [documentation](https://vercel.com/docs/ai-gateway/security-and-compliance).

[Read more](https://vercel.com/changelog/ai-gateway-now-runs-canary-zdr-audits)
