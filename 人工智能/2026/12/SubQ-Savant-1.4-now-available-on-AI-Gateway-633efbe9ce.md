---
title: "SubQ Savant 1.4 now available on AI Gateway"
source: "Vercel News"
category: "人工智能"
score: 78
published: "2026-12-02T08:00:00+08:00"
link: "https://vercel.com/changelog/subq-savant-1-4-now-available-on-ai-gateway"
tags: ["SubQ Savant 1.4", "4M上下文", "AI Gateway"]
---

# SubQ Savant 1.4 now available on AI Gateway

SubQ Savant 1.4上线Vercel AI Gateway，支持4M token上下文及图像PDF输入。

[阅读原文](https://vercel.com/changelog/subq-savant-1-4-now-available-on-ai-gateway)

## 内容

[SubQ Savant 1.4 from Subquadratic](https://vercel.com/ai-gateway/models/subq-savant-1.4) is now available on AI Gateway.

SubQ Savant 1.4 is a long-context reasoning model with a 4M-token context window, the largest on AI Gateway at launch and about twice the next largest.

That is enough to send a full codebase, a large contract set, or a long research archive in one request instead of chunking it or building a retrieval pipeline. The model accepts images and PDFs as well as text, so documents can go in as files. [Prompt caching](https://vercel.com/docs/ai-gateway/models-and-providers/prompt-caching) is implicit, so repeated requests over the same material hit the cache without any configuration.

A few behaviors differ from most models. [Reasoning](https://vercel.com/docs/ai-gateway/models-and-providers/reasoning) is always on: the effort can be low, high, or max, with high as the default, and the reasoning is returned encrypted, so responses report reasoning token counts but no reasoning text.

Use `subquadratic/subq-savant-1.4` as the model name:

To use it in Claude Code, Codex, Cursor, and more, install the latest Vercel CLI and run setup:

Then select `subquadratic/subq-savant-1.4` in the agent. See the [coding agents guide](https://vercel.com/docs/ai-gateway/coding-agents) for details.

Try SubQ Savant 1.4 in the [model playground](https://vercel.com/ai-gateway/models/subq-savant-1.4).

AI Gateway provides a unified API for calling models, tracking usage and cost, and configuring retries, failover, and performance optimizations for higher-than-provider uptime. It includes built-in [custom reporting](https://vercel.com/changelog/custom-reporting-ai-gateway), [Zero Data Retention support](https://vercel.com/blog/zdr-on-ai-gateway), [budgets for API keys](https://vercel.com/docs/ai-gateway/authentication-and-byok/api-keys), [routing rules](https://vercel.com/docs/ai-gateway/models-and-providers/routing-rules), and more.

AI Gateway reflects provider pricing with no markup and does not charge a platform fee on inference, including on [Bring Your Own Key](https://vercel.com/docs/ai-gateway/authentication-and-byok/byok) (BYOK) requests.

You can view [all language models](https://vercel.com/ai-gateway/models?type=text) available on AI Gateway.

[Read more](https://vercel.com/changelog/subq-savant-1-4-now-available-on-ai-gateway)
