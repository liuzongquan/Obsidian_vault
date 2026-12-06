---
title: "datasette-llm 0.2a0"
source: "Simon Willison's Weblog"
category: "综合"
score: 72
published: "2026-12-06T07:12:52+08:00"
link: "https://simonwillison.net/2026/Dec/5/datasette-llm/"
tags: ["datasette-llm", "datasette llm", "LLM CLI"]
---

# datasette-llm 0.2a0

Simon Willison 发布 datasette-llm 0.2a0，为 Datasette 增加 llm 子命令，可直接配置 API key 并使用 LLM 全部命令。

[阅读原文](https://simonwillison.net/2026/Dec/5/datasette-llm/)

## 内容

**Release:** [datasette-llm 0.2a0](https://github.com/datasette/datasette-llm/releases/tag/0.2a0)

Installing Datasette Agent always pulls in the `datasette-llm` dependency, which itself pulls in [LLM](https://llm.datasette.io/).

`datasette-llm` now adds a `datasette llm` sub-command to Datasette which makes all of the standard LLM commands available. This means that you can configure an API key like this:

```
datasette llm keys set openai
# Paste key here
```

Previously you needed to use LLM directly, but if you had installed Datasette using Homebrew or `uv tool install datasette` followed by the plugin then LLM would not be on your `$PATH`.

Tags: [llm](https://simonwillison.net/tags/llm), [datasette](https://simonwillison.net/tags/datasette), [generative-ai](https://simonwillison.net/tags/generative-ai), [datasette-agent](https://simonwillison.net/tags/datasette-agent), [ai](https://simonwillison.net/tags/ai), [llms](https://simonwillison.net/tags/llms)
