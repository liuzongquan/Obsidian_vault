---
title: "Vercel CDN adds cache bypass rules for frameworks"
source: "Vercel News"
category: "行业资讯"
score: 62
published: "2026-12-04T02:08:00+08:00"
link: "https://vercel.com/changelog/vercel-cdn-adds-cache-bypass-rules-for-frameworks"
tags: ["Vercel CDN", "afterCacheBypass", "Next.js 16.5"]
---

# Vercel CDN adds cache bypass rules for frameworks

Vercel CDN 新增 afterCacheBypass 缓存绕过规则，Next.js 16.5 首个接入，nextjs.org 相关请求超70%转为缓存命中。

[阅读原文](https://vercel.com/changelog/vercel-cdn-adds-cache-bypass-rules-for-frameworks)

## 内容

Frameworks can now add `afterCacheBypass` rules that serve or bypass a cached page based on headers from the request, the cached response, or both.

Bypass rules are set through the [Build Output API](https://vercel.com/docs/build-output-api), which frameworks can use to produce a Vercel deployment with platform features like Vercel Functions, routing, and caching.

Vercel checks the rules in order. If a rule matches, Vercel bypasses the cache and invokes the function, and the response is served with `x-vercel-cache: BYPASS`. If no rule matches, Vercel serves the cached page. Rules apply only to prerendered pages, not API routes or server-rendered pages.

[Next.js](https://nextjs.org/) is the first framework to use these rules. Previously, on partially prerendered pages, Next.js bypassed the cache for every request from [HTML-limited bots](https://nextjs.org/docs/app/api-reference/config/next-config-js/htmlLimitedBots) such as Bingbot and Slackbot. These bots need complete `<head>` metadata, and Next.js could not tell whether the cached page included it. [Next.js 16.5](https://nextjs.org/blog/next-16-5) bypasses only when the metadata is missing, with no configuration beyond upgrading. On nextjs.org, over 70% of those requests are now cache hits.

Read the [`afterCacheBypass` documentation](https://vercel.com/docs/build-output-api/configuration#aftercachebypass) to configure your first rule.

[Read more](https://vercel.com/changelog/vercel-cdn-adds-cache-bypass-rules-for-frameworks)
