---
title: "datasette-arrows 0.1a0"
source: "Simon Willison's Weblog"
category: "综合"
score: 70
published: "2026-11-19T01:09:59+08:00"
link: "https://simonwillison.net/2026/Nov/18/datasette-arrows/"
tags: ["datasette-arrows", "Arrow流式导出", "Claude Fable 5.2"]
---

# datasette-arrows 0.1a0

Simon Willison发布Datasette插件datasette-arrows，新增Apache Arrow IPC流式导出格式，插件几乎由Claude Fable 5.2一次生成。

[阅读原文](https://simonwillison.net/2026/Nov/18/datasette-arrows/)

## 内容

**Release:** [datasette-arrows 0.1a0](https://github.com/datasette/datasette-arrows/releases/tag/0.1a0)

[Datasette 1.0a43](https://docs.datasette.io/en/latest/changelog.html#a43-2026-11-15) added the ability for plugins to implement streaming export formats. Datasette core supports streaming CSV and TSV - you can export millions of lines of data from a table without needing to load it all into memory, because those two file formats support streaming data in chunks. The [register\_output\_renderer()](https://docs.datasette.io/en/latest/plugin_hooks.html#register-output-renderer-datasette) plugin hook can now be used to implement the same pattern for other formats.

I've learned never to release a new plugin feature without accompanying it with a plugin that uses it.

Claude Fable 5.2 suggested the [Apache Arrow streaming](https://arrow.apache.org/docs/python/ipc.html) format as a good option, and built this plugin in almost a single shot.

Add the plugin to Datasette (`datasette install datasette-arrows`) and the export dialog gains this new Arrow option:

![Export data modal for the threads table. The TSV and CSV exports are now joined by Arrow, showing "All 927 rows" and the text Apache Arrow IPC stream, for DuckDB, pandas, Polars and other tools. There is a Download button and a Copy URL button.](https://static.simonwillison.net/static/2026/arrow-export-dialog.webp)

This screenshot is from Datasette's `main` branch - the most recent release doesn't yet group streaming formats such as Arrow with the TSV and CSV in the "All rows in this table" section, but that's coming in the next alpha release.

Tags: [datasette](https://simonwillison.net/tags/datasette), [projects](https://simonwillison.net/tags/projects)
