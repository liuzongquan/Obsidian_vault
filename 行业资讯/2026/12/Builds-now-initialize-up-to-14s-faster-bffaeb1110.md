---
title: "Builds now initialize up to 14s faster"
source: "Vercel News"
category: "行业资讯"
score: 68
published: "2026-12-03T19:52:44+08:00"
link: "https://vercel.com/changelog/builds-now-initialize-up-to-14s-faster"
tags: ["Vercel", "构建缓存", "初始化提速"]
---

# Builds now initialize up to 14s faster

Vercel优化构建缓存恢复，构建初始化平均快2.3秒，P99快14秒，非AI主题。

[阅读原文](https://vercel.com/changelog/builds-now-initialize-up-to-14s-faster)

## 内容

The slowest build cache restores dropped from seconds to milliseconds.

The gain carries into build initialization, the stretch between build start and the build command running. Across all plans that phase is now 2.3s faster on average, and 6.5s faster at P90. The improvement grows with build cache size, with P99 improving most at 14s faster.

Two examples from real builds, measured before and after the change:

* A small Python backend: build initialization is now ~35% faster

  + The build cache restore went from 1.3s to 3ms
* One of our largest Next.js docs sites: build initialization is now ~30% faster

  + The build cache restore went from 8.6s to 8ms

Learn more in the [build cache documentation](https://vercel.com/docs/deployments/troubleshoot-a-build#understanding-build-cache).

[Read more](https://vercel.com/changelog/builds-now-initialize-up-to-14s-faster)
