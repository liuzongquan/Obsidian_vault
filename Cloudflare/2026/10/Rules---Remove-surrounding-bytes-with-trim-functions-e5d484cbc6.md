---
title: "Rules - Remove surrounding bytes with trim functions"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 62
published: "2026-10-14T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-10-14-trim-functions/"
tags: ["Cloudflare Rules", "trim函数"]
---

# Rules - Remove surrounding bytes with trim functions

Cloudflare Rules新增trim、trim_start、trim_end三个去除首尾字节的函数，所有套餐可用。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-10-14-trim-functions/)

## 内容

Cloudflare Rules supports three new functions for removing surrounding bytes. Use them to remove whitespace before comparing request values. All HTTP products support these functions on all plans:

* `trim()` removes bytes from both ends.
* `trim_start()` removes bytes from the start.
* `trim_end()` removes bytes from the end.

By default, these functions remove ASCII whitespace. An optional constant string specifies a custom set of bytes.

If the input value is nil, these functions return nil.

For example, this expression removes surrounding whitespace before comparing a header value:

```
trim(http.request.headers["x-label"][0]) eq "approved"
```

For details, refer to the [`trim()`](https://developers.cloudflare.com/ruleset-engine/rules-language/functions/#trim), [`trim_start()`](https://developers.cloudflare.com/ruleset-engine/rules-language/functions/#trim_start), and [`trim_end()`](https://developers.cloudflare.com/ruleset-engine/rules-language/functions/#trim_end) function references.
