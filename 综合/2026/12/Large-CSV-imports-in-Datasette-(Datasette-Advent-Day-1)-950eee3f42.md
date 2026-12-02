---
title: "Large CSV imports in Datasette (Datasette Advent Day 1)"
source: "Simon Willison's Weblog"
category: "综合"
score: 70
published: "2026-12-02T07:59:01+08:00"
link: "https://simonwillison.net/2026/Dec/1/large-csv-imports-in-datasette-datasette-advent-day-1/"
tags: ["Datasette", "CSV导入", "1.0a46"]
---

# Large CSV imports in Datasette (Datasette Advent Day 1)

Datasette 1.0a46新增任意大小CSV/TSV浏览器端流式导入，演示2.6万行数据秒级入库与分面分析。

[阅读原文](https://simonwillison.net/2026/Dec/1/large-csv-imports-in-datasette-datasette-advent-day-1/)

## 内容

**[Large CSV imports in Datasette (Datasette Advent Day 1)](https://www.youtube.com/watch?v=_M0VqicJWqA)**

My open source project Datasette has accumulated a *lot* of new features this year that I haven't done a great job in explaining. I've decided to fix that this December through an advent calendar format: every day up to Christmas I'll be publishing a short video demonstrating a new feature of Datasette or the wider Datasette plugin ecosystem.

Today's covers a feature that I just landed in [Datasette 1.0a46](https://docs.datasette.io/en/latest/changelog.html#a46-2026-12-01) a few hours ago: large CSV imports. You can now import CSV or TSV files of any size into a Datasette table using the browser upload tool - the files are streamed and parsed in your browser and sent to the Datasette insert API in batches.

In the video I import 26,000 rows of [iNaturalist](https://www.inaturalist.org/home) observation data in just a few seconds. I then go on to show faceting to analyze data, plus a new UI for selecting and reordering the columns in a table.

Tags: [csv](https://simonwillison.net/tags/csv), [youtube](https://simonwillison.net/tags/youtube), [datasette](https://simonwillison.net/tags/datasette), [inaturalist](https://simonwillison.net/tags/inaturalist)
