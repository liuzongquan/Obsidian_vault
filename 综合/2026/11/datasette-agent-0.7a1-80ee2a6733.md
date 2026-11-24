---
title: "datasette-agent 0.7a1"
source: "Simon Willison's Weblog"
category: "综合"
score: 72
published: "2026-11-24T11:45:57+08:00"
link: "https://simonwillison.net/2026/Nov/24/datasette-agent/"
tags: ["datasette", "iframe侧栏", "导航改进"]
---

# datasette-agent 0.7a1

datasette-agent 0.7a1改进iframe侧栏的fragment hash导航，修复与图表插件集成问题。

[阅读原文](https://simonwillison.net/2026/Nov/24/datasette-agent/)

## 内容

**Release:** [datasette-agent 0.7a1](https://github.com/datasette/datasette-agent/releases/tag/0.7a1)

I small improvement to [Datasette Agent](https://agent.datasette.io/): chat sessions can open an iframe side panel, and that panel can then navigate to different pages. This version improves navigation by fragment hashes, for deeper integration with other Datasette plugins that update fragment hashes when the user interacts with the plugin in a way that changes state.

I built this in order to fix some bugs with the much more exciting [datasette-charts 0.2a0 release](https://simonwillison.net/2026/Nov/24/datasette-charts/).

Tags: [datasette-agent](https://simonwillison.net/tags/datasette-agent), [datasette](https://simonwillison.net/tags/datasette)
