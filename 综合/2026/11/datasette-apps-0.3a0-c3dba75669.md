---
title: "datasette-apps 0.3a0"
source: "Simon Willison's Weblog"
category: "综合"
score: 62
published: "2026-11-04T08:29:36+08:00"
link: "https://simonwillison.net/2026/Nov/4/datasette-apps/"
tags: ["datasette-apps", "HTML应用", "存储查询授权"]
---

# datasette-apps 0.3a0

datasette-apps 0.3a0支持用LLM创建HTML应用，并新增存储查询授权工具。

[阅读原文](https://simonwillison.net/2026/Nov/4/datasette-apps/)

## 内容

**Release:** [datasette-apps 0.3a0](https://github.com/datasette/datasette-apps/releases/tag/0.3a0)

Datasette Apps adds support for hosting and editing custom HTML applications inside of Datasette.

These can be created by hand, but it's easier to create them using LLMs via [Datasette Agent](https://agent.datasette.io/). This release improves that integration:

> * Apps can now be tagged in Datasette Agent chat messages by typing `#`, which autocompletes from the apps the user has permission to view.
> * New `app_add_stored_queries()` and `app_remove_stored_queries()` tools let the agent manage which stored queries an app is allowed to call. Granting a write query requires approval from the user first.
> * `app_create()` now checks that each requested stored query exists and that the user can view it, and asks the user to approve any write queries before the app is created.
> * The "View app" buttons shown by the agent tools, and the links on `#` app references, now open the app full screen in the Datasette Agent panel.

Tags: [datasette](https://simonwillison.net/tags/datasette), [datasette-agent](https://simonwillison.net/tags/datasette-agent), [datasette-apps](https://simonwillison.net/tags/datasette-apps)
