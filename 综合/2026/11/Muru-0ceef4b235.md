---
title: "Muru"
source: "Simon Willison's Weblog"
category: "综合"
score: 68
published: "2026-11-22T07:56:28+08:00"
link: "https://simonwillison.net/2026/Nov/21/muru/"
tags: ["Muru", "ASGI/WSGI", "Rust服务器"]
---

# Muru

Simon Willison 介绍 Graham Dumpleton 用 AI 辅助开发的 Rust 服务器 Muru，用于运行 Python 的 ASGI 与 WSGI 应用，并汇总其系列设计文章。

[阅读原文](https://simonwillison.net/2026/Nov/21/muru/)

## 内容

**[Muru](https://github.com/muruhq/muru)**

Graham Dumpleton started [mod\_wsgi](https://modwsgi.readthedocs.io/) 20 years ago, and has been thinking about the ideal way to serve Python web applications in production ever since.

Muru is his new, AI-assisted Rust server that aims to provide the best possible tools for running ASGI and WSGI Python apps both in development and production.

As [he did with wrapture](https://simonwillison.net/2026/Sep/11/wrapture/), he's been publishing an extraordinarily detailed account of the project as he works on it - as part of his development process.

Here's everything he's published so far, all in the last three weeks:

* 2026-11-04 — [Twenty years of mod\_wsgi, and what comes next](https://grahamdumpleton.me/posts/2026/11/twenty-years-of-mod-wsgi/)
* 2026-11-05 — [A first look at Muru](https://grahamdumpleton.me/posts/2026/11/a-first-look-at-muru/)
* 2026-11-07 — [Muru: looking inside the workers](https://grahamdumpleton.me/posts/2026/11/muru-looking-inside-the-workers/)
* 2026-11-08 — [Muru: how it fits together](https://grahamdumpleton.me/posts/2026/11/muru-how-it-fits-together/)
* 2026-11-09 — [Muru: import once, fork many](https://grahamdumpleton.me/posts/2026/11/muru-import-once-fork-many/)
* 2026-11-10 — [Muru: HTTPS in development](https://grahamdumpleton.me/posts/2026/11/muru-https-in-development/)
* 2026-11-11 — [Muru: WSGI and ASGI together](https://grahamdumpleton.me/posts/2026/11/muru-wsgi-and-asgi-together/)
* 2026-11-11 — [AI as a lifestyle choice](https://grahamdumpleton.me/posts/2026/11/ai-as-a-lifestyle-choice/)
* 2026-11-12 — [Muru: releases, not restarts](https://grahamdumpleton.me/posts/2026/11/muru-releases-not-restarts/)
* 2026-11-13 — [Muru: canaries without a service mesh](https://grahamdumpleton.me/posts/2026/11/muru-canaries-without-a-service-mesh/)
* 2026-11-14 — [Muru: a better tenant in a container](https://grahamdumpleton.me/posts/2026/11/muru-a-better-tenant-in-a-container/)
* 2026-11-15 — [Muru: working with Kubernetes, not around it](https://grahamdumpleton.me/posts/2026/11/muru-working-with-kubernetes-not-around-it/)
* 2026-11-16 — [Muru: scaling from what the workers report](https://grahamdumpleton.me/posts/2026/11/muru-scaling-from-what-the-workers-report/)
* 2026-11-17 — [Muru: scaling to zero](https://grahamdumpleton.me/posts/2026/11/muru-scaling-to-zero/)
* 2026-11-18 — [Muru: overlays on a schedule](https://grahamdumpleton.me/posts/2026/11/muru-overlays-on-a-schedule/)
* 2026-11-19 — [Muru: noticing and responding](https://grahamdumpleton.me/posts/2026/11/muru-noticing-and-responding/)
* 2026-11-20 — [Muru: a toolbar on every page](https://grahamdumpleton.me/posts/2026/11/muru-a-toolbar-on-every-page/)
* 2026-11-21 — [Muru: tracing in the toolbar](https://grahamdumpleton.me/posts/2026/11/muru-tracing-in-the-toolbar/)

That post about [AI as a lifestyle choice](https://grahamdumpleton.me/posts/2026/11/ai-as-a-lifestyle-choice/) is particularly worth a read:

> The AI may be doing a lot of the work on the surface, but deciding what isn't good enough yet is still down to me, and twenty years of getting things wrong with mod\_wsgi turns out to be useful for that. I am prepared to put in the hard work to keep polishing Muru until it is something I would trust, and something you would too.

Tags: [graham-dumpleton](https://simonwillison.net/tags/graham-dumpleton), [modwsgi](https://simonwillison.net/tags/modwsgi), [python](https://simonwillison.net/tags/python), [wsgi](https://simonwillison.net/tags/wsgi), [ai](https://simonwillison.net/tags/ai), [rust](https://simonwillison.net/tags/rust), [asgi](https://simonwillison.net/tags/asgi), [generative-ai](https://simonwillison.net/tags/generative-ai), [llms](https://simonwillison.net/tags/llms), [ai-assisted-programming](https://simonwillison.net/tags/ai-assisted-programming)
