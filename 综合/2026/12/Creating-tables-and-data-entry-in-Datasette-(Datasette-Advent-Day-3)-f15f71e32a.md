---
title: "Creating tables and data entry in Datasette (Datasette Advent Day 3)"
source: "Simon Willison's Weblog"
category: "综合"
score: 66
published: "2026-12-04T07:59:21+08:00"
link: "https://simonwillison.net/2026/Dec/3/creating-tables-and-data-entry/"
tags: ["Datasette", "建表UI", "外键配置"]
---

# Creating tables and data entry in Datasette (Datasette Advent Day 3)

Simon Willison演示Datasette新建数据表、插入更新数据与配置外键及多对多关系的操作。

[阅读原文](https://simonwillison.net/2026/Dec/3/creating-tables-and-data-entry/)

## 内容

**[Creating tables and data entry in Datasette (Datasette Advent Day 3)](https://www.youtube.com/watch?v=i3dfR7xm3iI)**

Today's video covers creating tables in Datasette, inserting and updating data, altering tables, and setting up foreign key and many-to-many relationships. It also features the new ability to set the "label column" for a table ([added in Datasette 1.0a47](https://docs.datasette.io/en/latest/changelog.html#label-templates-and-setting-a-table-s-label-column)), so that when that table is included in a relationship Datasette knows which columns to use to summarize it.

In this video I used this `uvx` command to launch Datasette without needing to first install it:

```
uvx --pre datasette sightings.db --create --root
```

The `--pre` gets me the latest Datasette alpha, `--create` causes it to create that `sightings.db` database if it does not yet exist, and the `--root` option gives me a URL in my terminal I can use to sign in as root, ensuring I have the permissions needed to create and alter tables and insert data.

Tags: [youtube](https://simonwillison.net/tags/youtube), [datasette](https://simonwillison.net/tags/datasette)
