---
title: "llm-tools-datasette 0.1.1"
source: "Simon Willison's Weblog"
category: "综合"
score: 68
published: "2026-10-19T07:43:09+08:00"
link: "https://simonwillison.net/2026/Oct/18/llm-tools-datasette/"
tags: ["llm-tools-datasette", "httpx2", "插件修复"]
---

# llm-tools-datasette 0.1.1

Simon Willison 发布 llm-tools-datasette 0.1.1，修复 LLM 0.33 切换到 httpx2 后该插件未声明依赖导致的报错。

[阅读原文](https://simonwillison.net/2026/Oct/18/llm-tools-datasette/)

## 内容

**Release:** [llm-tools-datasette 0.1.1](https://github.com/simonw/llm-tools-datasette/releases/tag/0.1.1)

When I switched LLM over to [httpx2](https://github.com/pydantic/httpx2) in [LLM 0.33](https://llm.datasette.io/en/stable/changelog.html#v0-33) I forget that this would break any plugins which used `httpx` without directly depending on it. `llm-tools-datasette` was one of those plugins, now fixed.

Tags: [datasette](https://simonwillison.net/tags/datasette), [llm](https://simonwillison.net/tags/llm)
