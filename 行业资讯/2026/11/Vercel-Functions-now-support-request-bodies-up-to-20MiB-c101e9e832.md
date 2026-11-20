---
title: "Vercel Functions now support request bodies up to 20MiB"
source: "Vercel News"
category: "行业资讯"
score: 68
published: "2026-11-20T21:00:00+08:00"
link: "https://vercel.com/changelog/vercel-functions-now-support-request-bodies-up-to-20mib"
tags: ["Vercel Functions", "20MiB", "请求体上限"]
---

# Vercel Functions now support request bodies up to 20MiB

Vercel Functions公开测试支持最大20MiB入站请求体，需开启环境变量并满足4GB内存配置，Edge运行时仍限4.5MB。

[阅读原文](https://vercel.com/changelog/vercel-functions-now-support-request-bodies-up-to-20mib)

## 内容

[Vercel Functions](https://vercel.com/docs/functions/limitations) now accept inbound request bodies up to 20MiB, up from 4.5MB, in Public Beta.

To turn this on, set the `VERCEL_SUPPORT_LARGE_REQUEST_BODY=1` environment variable. The opt-in applies to the whole project in the environment where you set it, so you can test the larger limit on preview before enabling it in production. It requires the project's functions to use the performance memory setting of 4GB. It applies to functions on the Node.js, Python, and Bun runtimes, and to Routing Middleware. Functions and Routing Middleware on the Edge runtime keep the 4.5MB cap and return 413 on oversize bodies, so moving them onto the larger limit means switching to the Node.js runtime with `runtime: 'nodejs'`, or `proxy.ts` in Next.js.

When a project opts in, Routing Middleware receives request headers and metadata but no request body, enforced at the project level. Middleware still runs and still sees every other request header, so body-dependent middleware behavior is the one thing that becomes unavailable. This avoids sending the body twice, to both middleware and the target function, which would raise cost and time to first byte.

When handling larger request bodies, read the body promptly and avoid holding it in memory to prevent backpressure and memory issues.

Learn more in the [Vercel Functions limitations documentation](https://vercel.com/docs/functions/limitations).

[Read more](https://vercel.com/changelog/vercel-functions-now-support-request-bodies-up-to-20mib)
