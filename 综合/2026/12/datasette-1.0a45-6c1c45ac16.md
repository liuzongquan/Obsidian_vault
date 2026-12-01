---
title: "datasette 1.0a45"
source: "Simon Willison's Weblog"
category: "综合"
score: 62
published: "2026-12-01T08:04:32+08:00"
link: "https://simonwillison.net/2026/Dec/1/datasette/"
tags: ["datasette", "多对多关系", "alpha版"]
---

# datasette 1.0a45

datasette 1.0a45 发布，新增表与行页面上的多对多关系展示与编辑功能。

[阅读原文](https://simonwillison.net/2026/Dec/1/datasette/)

## 内容

**Release:** [datasette 1.0a45](https://github.com/simonw/datasette/releases/tag/1.0a45)

This alpha introduces a major new feature: **many-to-many relationship** display and editing across both tables and row pages.

The [documentation](https://docs.datasette.io/en/latest/many_to_many.html) has details and screenshots, or you can watch a demo video [in the PR for the new feature](https://github.com/simonw/datasette/pull/3133). Here's what it looks like on a table:

![A movies table in Datasette. A column headed "people via movie_actors" shows each movie's actors as pills split in two, such as "Sigourney Weaver | Ripley", and a column headed "genres via movie_genres" shows plain pills such as "Science fiction".](https://docs.datasette.io/en/latest/_images/many-to-many-table.webp)

Tags: [datasette](https://simonwillison.net/tags/datasette)
