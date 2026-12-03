---
title: "Show HN: A local SQL workspace for CSVs and databases, for you and your AI agent"
source: "Hacker News · AI（hnrss 第三方聚合）"
category: "英文社区"
score: 65
published: "2026-12-03T11:56:54+08:00"
link: "https://news.ycombinator.com/item?id=50740545"
tags: ["Superintendent", "SQL工作台", "MCP"]
---

# Show HN: A local SQL workspace for CSVs and databases, for you and your AI agent

开发者开源本地SQL工作台Superintendent，支持40GB CSV导入、多库联查，并可接入Claude Code或Codex等Agent。

[阅读原文](https://news.ycombinator.com/item?id=50740545)

## 内容

Hi HN, I'm Tanin. I posted an earlier version of Superintendent here in 2021 (<https://news.ycombinator.com/item?id=27871574>). I've since rewritten it from scratch, and it's now free and open source (MIT).

At Stripe, I reconciled millions of rows of CSV exports against our internal database. Spreadsheets choked on the file size. With scripts and DuckDB, I spent the first 20 minutes fixing column names and types, then read results 100 rows at a time in a terminal. The DuckDB UI helps, but I found it too rough for hours of digging through high-volume data every day.

Superintendent is a desktop app that puts all of that in one window:

- Import CSVs (up to 40GB). Column names and types are cleaned up automatically.
- Connect to Postgres, MySQL, SQLite, ClickHouse, and Snowflake, and join them with your CSVs in plain SQL.
- Scroll through millions of rows, and edit cells right in the grid.
- Save the workspace and rerun your checks after the next migration.

You can also chat with Claude Code or Codex inside the app, using the CLI you already have installed, or connect any agent over MCP. The agent works in the same workspace as you, so you can watch what it does and fix what looks off.

Everything runs locally, and there's no account. Your data only leaves your machine if you use an AI agent.

Mac and Windows today, Linux coming soon.

Website: <https://superintendent.app>

Source code: <https://github.com/tanin47/superintendent>

I'd love for you to try it out and let me know if you have any feedback.

---

Comments URL: <https://news.ycombinator.com/item?id=50740545>

Points: 2

# Comments: 0
