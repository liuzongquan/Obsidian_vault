---
title: "llm 0.37.3"
source: "Simon Willison's Weblog"
category: "综合"
score: 72
published: "2026-11-17T07:57:26+08:00"
link: "https://simonwillison.net/2026/Nov/16/llm/"
tags: ["llm 0.37.3", "SQLite兼容", "CLI工具"]
---

# llm 0.37.3

Simon Willison 发布 llm 0.37.3 修复版，主要解决 SQLite 3.54.1 升级后破坏日志代码的问题。

[阅读原文](https://simonwillison.net/2026/Nov/16/llm/)

## 内容

**Release:** [llm 0.37.3](https://github.com/simonw/llm/releases/tag/0.37.3)

A bug fix release for [LLM](https://llm.datasette.io), mainly to cover a problem with the most recent Homebrew package of the software.

Homebrew now ships the latest SQLite, [3.54.1](https://www.sqlite.org/releaselog/3_54_1.html), which includes [a fix](https://sqlite.org/bugs/info/2026-10-12T13:52:22Z) that [broke LLM's logging code](https://github.com/simonw/llm/issues/1879).

Short version: in SQLite 3.54.0 the following SQL:

```
select json_object('a', (select json_array(1)))
```

Returns this:

```
{"a":[1]}
```

But in 3.54.1 the same query returns this:

```
{"a":"[1]"}
```

According [to D. Richard Hipp](https://sqlite.org/forum/forumpost/dff1a343157e422f):

> That was a bug fix. Per the documentation, (SELECT json\_array(...)) returns SQL text, not JSON. Hence the 3.54.1 behavior is correct and 3.54.0 was a bug.

The workaround looks like this:

```
select json_object('a', json((select json_array(1))))
```

Tags: [llm](https://simonwillison.net/tags/llm), [webassembly](https://simonwillison.net/tags/webassembly), [sqlite](https://simonwillison.net/tags/sqlite), [generative-ai](https://simonwillison.net/tags/generative-ai), [ai](https://simonwillison.net/tags/ai), [llms](https://simonwillison.net/tags/llms), [d-richard-hipp](https://simonwillison.net/tags/d-richard-hipp)
