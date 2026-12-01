---
title: "ty 1.0"
source: "Simon Willison's Weblog"
category: "综合"
score: 62
published: "2026-12-02T05:53:09+08:00"
link: "https://simonwillison.net/2026/Dec/1/ty/"
tags: ["ty 1.0", "Astral", "类型检查器"]
---

# ty 1.0

Astral 的 Python 类型检查器 ty 发布 1.0，OpenAI 内部迁移后中位提速 24 倍、峰值内存降 73%。

[阅读原文](https://simonwillison.net/2026/Dec/1/ty/)

## 内容

**[ty 1.0](https://astral.sh/blog/ty-1.0)**

Astral's fast type checker for Python has hit 1.0, and they now "recommend it for production use".
> [ty](https://github.com/astral-sh/ty) is now the default and most widely-deployed type checker at OpenAI, providing coverage for many millions of lines of critical Python. Internally, migrating to ty resulted in a median **24x speedup** and **73% reduction in peak memory usage**.

It has [built-in support for Django](https://docs.astral.sh/ty/features/third-party/django/) provided the [django-types](https://pypi.org/project/django-types/) package is also installed.

Via [Hacker News](https://news.ycombinator.com/item?id=50717444)

Tags: [django](https://simonwillison.net/tags/django), [python](https://simonwillison.net/tags/python), [openai](https://simonwillison.net/tags/openai), [astral](https://simonwillison.net/tags/astral), [ty](https://simonwillison.net/tags/ty)
