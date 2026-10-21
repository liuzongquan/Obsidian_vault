---
title: "Routing Middleware now supports Python"
source: "Vercel News"
category: "行业资讯"
score: 60
published: "2026-10-22T01:00:00+08:00"
link: "https://vercel.com/changelog/routing-middleware-now-supports-python"
tags: ["Vercel", "路由中间件", "Python"]
---

# Routing Middleware now supports Python

Vercel 路由中间件现支持用 Python 编写，基于 ASGI/WSGI 在请求到达应用前做重写、重定向或拦截。

[阅读原文](https://vercel.com/changelog/routing-middleware-now-supports-python)

## 内容

You can now write [routing middleware](https://vercel.com/docs/routing-middleware) in Python for FastAPI, Flask, Django, and other Python apps. It runs before requests reach your app, and can rewrite, redirect, or answer them.

To set it up, point the `proxy` entrypoint in `vercel.toml` at your proxy:

Your middleware is an ASGI or WSGI app that runs separately from your main app, with only the packages in the `vercel.proxy` dependency group of your `pyproject.toml`. Add the packages your middleware imports to that group:

The [`vercel-proxy`](https://pypi.org/project/vercel-proxy/) package provides utilities for writing routing middleware on Vercel, including a `Proxy` app that routes requests by path:

Requests that match no route continue to your app unchanged.

For more information, see the [Routing Middleware Python reference](https://vercel.com/docs/routing-middleware/python-reference).

[Read more](https://vercel.com/changelog/routing-middleware-now-supports-python)
