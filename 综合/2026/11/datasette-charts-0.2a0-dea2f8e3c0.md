---
title: "datasette-charts 0.2a0"
source: "Simon Willison's Weblog"
category: "综合"
score: 75
published: "2026-11-24T12:24:29+08:00"
link: "https://simonwillison.net/2026/Nov/24/datasette-charts/"
tags: ["datasette", "Agent集成", "图表生成"]
---

# datasette-charts 0.2a0

Simon Willison发布datasette-charts 0.2a0，可与Datasette Agent对话生成图表。

[阅读原文](https://simonwillison.net/2026/Nov/24/datasette-charts/)

## 内容

**Release:** [datasette-charts 0.2a0](https://github.com/datasette/datasette-charts/releases/tag/0.2a0)

I introduced this new charting plugin for Datasette [yesterday](https://simonwillison.net/2026/Nov/23/datasette-charts/). Today it's gained integration with [Datasette Agent](https://agent.datasette.io/), so now you can ask chat for a chart and it will create one for you using the same underlying chart suggestion and generation tools.

Here's a demo video, recorded on [agent.datasette.io](https://agent.datasette.io/) where you can sign in with GitHub to try the plugin yourself:

[![

[Download the video (MP4)](https://static.simonwillison.net/static/cors-allow/2026/datasette-charts-agent-demo.mp4)
](https://static.simonwillison.net/static/cors-allow/2026/datasette-charts-agent-demo.webp)](https://static.simonwillison.net/static/cors-allow/2026/datasette-charts-agent-demo.mp4)

I prompt Datasette Agent to "Use #stats to show sqlite-utils downloads over time as a chart" - where typing "#stats" opens a table search box. It shows me a chart inline in the chat, and when I click "Open in the chart builder" it opens the chart in a panel along with the table page. I use the table page to switch to a chart of "datasette", then when I ask the agent "what does the chart show?" it notices that I changed the content in the panel and describes the new Datasette chart to me.

Here's [a Markdown export](https://gist.github.com/simonw/12646fcc72dddae3d4ac04b496c20af2) of the chat from the video.

Tags: [datasette-agent](https://simonwillison.net/tags/datasette-agent), [datasette](https://simonwillison.net/tags/datasette), [visualization](https://simonwillison.net/tags/visualization)
