---
title: "datasette 1.0a46"
source: "Simon Willison's Weblog"
category: "综合"
score: 70
published: "2026-12-02T07:08:10+08:00"
link: "https://simonwillison.net/2026/Dec/1/datasette-2/"
tags: ["datasette", "CSV批量导入", "外键关联行"]
---

# datasette 1.0a46

Simon Willison 发布 datasette 1.0a46，新增大型 CSV 导入，以及行页面展示关联外键行。

[阅读原文](https://simonwillison.net/2026/Dec/1/datasette-2/)

## 内容

**Release:** [datasette 1.0a46](https://github.com/simonw/datasette/releases/tag/1.0a46)

The big new feature in this alpha is large CSV imports, which I demonstrate in [the first video](https://simonwillison.net/2026/Dec/1/large-csv-imports-in-datasette-datasette-advent-day-1/) in a new advent calendar series that I'm planning on running up to Christmas.

Also in this release: row pages now list incoming many-to-one foreign key rows, in a similar format to the new [many-to-many feature](https://docs.datasette.io/en/latest/many_to_many.html#seeing-related-rows), e.g. at the bottom of [this legislators database page for Alexandria Ocasio-Cortez](https://datasette.io/legislators/legislators/O000172):

![Screenshot of a "Related rows" panel from a database web interface, listing three related tables with linked row IDs shown as pill-shaped buttons: "Related rows" heading, then "legislator_terms where legislator_id = this 4 total" with buttons "44981", "44980", "44979", "44978"; then "offices where legislator_id = this 2 total" with buttons "O000172-queens", "O000172-bronx"; then "social_media where legislator_id = this 1 total" with button "O000172". The "4 total", "2 total" and "1 total" text is underlined as links.](https://static.simonwillison.net/static/2026-12-01/CleanShot%202026-12-01%20at%204.48.18%20PM.png)

Tags: [datasette](https://simonwillison.net/tags/datasette)
