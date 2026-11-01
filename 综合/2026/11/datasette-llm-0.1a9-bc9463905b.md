---
title: "datasette-llm 0.1a9"
source: "Simon Willison's Weblog"
category: "综合"
score: 62
published: "2026-11-01T06:10:01+08:00"
link: "https://simonwillison.net/2026/Oct/31/datasette-llm/"
tags: ["datasette-llm", "默认模型", "插件更新"]
---

# datasette-llm 0.1a9

datasette-llm 0.1a9 发布，自动继承 LLM 默认模型，Datasette Agent 无需再手动指定模型。

[阅读原文](https://simonwillison.net/2026/Oct/31/datasette-llm/)

## 内容

**Release:** [datasette-llm 0.1a9](https://github.com/datasette/datasette-llm/releases/tag/0.1a9)

I have some big upgrades to [Datasette Agent](https://agent.datasette.io/) in the pipeline, but in the meantime here's a tiny user experience improvement to the underlying `datasette-llm` plugin.

It now picks up the default model used by [LLM](https://llm.datasette.io/), which means you can start using Datasette Agent without needing to explicitly configure a default model:

```
uvx --with datasette-agent datasette content.db --internal internal.db
```

Previously you would also need to specify a model with `-s plugins.datasette-agent.default_model gpt-6-astra`.

Tags: [datasette](https://simonwillison.net/tags/datasette), [llm](https://simonwillison.net/tags/llm), [datasette-agent](https://simonwillison.net/tags/datasette-agent)
