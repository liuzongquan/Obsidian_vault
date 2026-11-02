---
title: "If in doubt, delete the uv.lock file"
source: "Simon Willison's Weblog"
category: "综合"
score: 62
published: "2026-11-02T07:24:22+08:00"
link: "https://simonwillison.net/2026/Nov/1/delete-uv-lock-first/"
tags: ["uv.lock", "Python 3.15", "依赖报错"]
---

# If in doubt, delete the uv.lock file

Simon Willison 分享：升级到 Python 3.15 后，遇到依赖构建报错时，可删除 uv.lock 并重跑以做修复。

[阅读原文](https://simonwillison.net/2026/Nov/1/delete-uv-lock-first/)

## 内容

I've been getting the occasional confusing Python dependency error since switching over to Python 3.15 and the rule I'm having to remember is:

**If in doubt, delete the uv.lock file**

Most of my projects are libraries which don't include a `uv.lock` file, since it's rude for a library dependency to lock versions for anything else that uses it.

Running `uv run pytest` etc tends to leave `uv.lock` files lying around, which are listed in `.gitignore` and so do not get committed to my repositories.

But... sometimes that `uv.lock` pins a version of a dependency that doesn't yet have a Python 3.15 wheel. An example from earlier today:

```
error: Failed to build `watchfiles==1.1.1`
  cause: Call to `maturin.build_wheel` failed

error: the configured Python interpreter version (3.15) is newer
than PyO3's maximum supported version (3.14)
```

Deleting that file and running `uv run pytest` again usually fixes the problem.

Tags: [uv](https://simonwillison.net/tags/uv), [til](https://simonwillison.net/tags/til), [python](https://simonwillison.net/tags/python)
