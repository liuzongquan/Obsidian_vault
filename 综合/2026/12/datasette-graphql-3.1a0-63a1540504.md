---
title: "datasette-graphql 3.1a0"
source: "Simon Willison's Weblog"
category: "综合"
score: 60
published: "2026-12-04T03:04:57+08:00"
link: "https://simonwillison.net/2026/Dec/3/datasette-graphql/"
tags: ["datasette-graphql", "GraphiQL", "认证查询"]
---

# datasette-graphql 3.1a0

Simon Willison 发布 datasette-graphql 3.1a0，查询支持登录身份鉴权，GraphiQL 升级至 4.1.2。

[阅读原文](https://simonwillison.net/2026/Dec/3/datasette-graphql/)

## 内容

**Release:** [datasette-graphql 3.1a0](https://github.com/simonw/datasette-graphql/releases/tag/3.1a0)

The most notable features in this release for the Datasette GraphQL API endpoint plugin:

* GraphQL queries now run as the signed-in actor, so they work on instances and tables that require authentication - whether the actor signed in with a cookie or an API token. [#97](https://github.com/simonw/datasette-graphql/issues/97)
* Upgraded the bundled GraphiQL from 1.5.1 to 4.1.2. [#106](https://github.com/simonw/datasette-graphql/pull/106)
* GraphiQL now sends queries to the correct endpoint when Datasette is running with a `base_url`, including in [Datasette Lite](https://lite.datasette.io/). [#106](https://github.com/simonw/datasette-graphql/pull/106)
* Now requires Datasette 1.0a47 or later.

Getting GraphiQL working with Datasette Lite was worthwhile because it means I can now link to live demos of different queries without needing to run a dedicated server. The README has links to those in a bunch of places now, for example [this one](https://lite.datasette.io/?install=datasette-graphql&url=https://gist.githubusercontent.com/simonw/77d1a7cdb8df33e32b5f7fcd9c31405d/raw/github.db#/graphql/github?query=%0A%7B%0A%20%20issues%20%7B%0A%20%20%20%20nodes%20%7B%0A%20%20%20%20%20%20number%0A%20%20%20%20%20%20title%0A%20%20%20%20%20%20user%20%7B%0A%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20login%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A).

I had to bump to [GraphiQL 4.1.2](https://github.com/graphql/graphiql/blob/main/packages/graphiql/CHANGELOG.md#412) but no later because GraphiQL versions 5 and 6 switch CodeMirror out for Monaco, and Monaco still doesn't have a good story for running on a mobile phone.

Tags: [datasette](https://simonwillison.net/tags/datasette), [graphql](https://simonwillison.net/tags/graphql)
