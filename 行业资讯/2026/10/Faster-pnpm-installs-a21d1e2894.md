---
title: "Faster pnpm installs"
source: "Vercel News"
category: "行业资讯"
score: 60
published: "2026-10-26T08:00:00+08:00"
link: "https://vercel.com/changelog/faster-pnpm-installs"
tags: ["pnpm安装提速", "构建缓存", "Vercel"]
---

# Faster pnpm installs

Vercel 优化构建前的依赖安装，恢复缓存时平均安装耗时降低 14%，依赖未变时可毫秒级完成。

[阅读原文](https://vercel.com/changelog/faster-pnpm-installs)

## 内容

pnpm installs on Vercel are now faster, reducing the time spent installing dependencies before your build.

For Pro deployments with restored build cache, we observed 14% lower average install times with the optimization enabled.

Vercel now reuses successful dependency verification across deployments. In the best case, when dependencies are unchanged and the previous verification can be reused, installs can complete in milliseconds.

Before:

type: embedded-entry-inline id: 4AGN257WKPLKtImRHWI6pR

After:

type: embedded-entry-inline id: 7khPGeUapv18SPPoDw6Wq4

This improvement is available on all plans and applies automatically, with no configuration required.

[Read more](https://vercel.com/changelog/faster-pnpm-installs)
