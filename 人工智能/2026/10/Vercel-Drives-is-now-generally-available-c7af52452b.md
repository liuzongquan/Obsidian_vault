---
title: "Vercel Drives is now generally available"
source: "Vercel News"
category: "人工智能"
score: 72
published: "2026-10-15T08:00:00+08:00"
link: "https://vercel.com/changelog/vercel-drives-is-now-generally-available"
tags: ["Vercel Drives", "沙箱", "GA"]
---

# Vercel Drives is now generally available

Vercel Drives 正式 GA，为 Vercel Sandbox 提供可挂载与 fork 的持久化目录存储。

[阅读原文](https://vercel.com/changelog/vercel-drives-is-now-generally-available)

## 内容

[Vercel Drives](https://vercel.com/docs/sandbox/concepts/drives) is now generally available for [Vercel Sandbox](https://vercel.com/docs/sandbox) on Hobby, Pro, and Enterprise.

A Drive is persistent storage that you mount as a directory in a Vercel Sandbox. Its files remain available after the sandbox stops, so later runs and other sandboxes can access them by mounting the same Drive.

Use Drives to preserve an agent’s workspace or file-based memory across runs, or to make datasets, models, dependencies, and build artifacts available across sandboxes.

You can also fork a Drive into independent writable Drives. Forks inherit the source Drive's data, region, and maximum size, then store their own changes. Parallel workers can start with the same files and make changes without affecting the original or one another.

Learn more in the [Drives documentation](https://vercel.com/docs/sandbox/concepts/drives).

[Read more](https://vercel.com/changelog/vercel-drives-is-now-generally-available)
