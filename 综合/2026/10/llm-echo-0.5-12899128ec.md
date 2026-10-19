---
title: "llm-echo 0.5"
source: "Simon Willison's Weblog"
category: "综合"
score: 67
published: "2026-10-19T07:16:16+08:00"
link: "https://simonwillison.net/2026/Oct/18/llm-echo/"
tags: ["llm-echo", "token用量", "调试插件"]
---

# llm-echo 0.5

llm-echo 0.5 发布，模拟 token 用量统计开始计入工具调用、系统提示与推理 token。

[阅读原文](https://simonwillison.net/2026/Oct/18/llm-echo/)

## 内容

**Release:** [llm-echo 0.5](https://github.com/simonw/llm-echo/releases/tag/0.5)

I'm working towards a new [LLM](https://llm.datasette.io/) release, and testing PRs caused me to revisit the `llm-echo` debug plugin. This plugin provides a "model" which doesn't involve an LLM at all - it just repeats back the prompts that have been fed to it. The new release now updates the simulated token usage counts to take tool calls, system prompts, and reasoning tokens into account.

Example usage:

```
uvx --with llm-echo llm -m echo 'hi there' -o thinking 1 --usage
```

Outputs:

```
First I consider the prompt, then I decide what to say.
{
  "prompt": "hi there",
  "system": "",
  "attachments": [],
  "stream": true,
  "previous": []
}
Token usage: 2 input, 24 output
```

Tags: [llm](https://simonwillison.net/tags/llm)
