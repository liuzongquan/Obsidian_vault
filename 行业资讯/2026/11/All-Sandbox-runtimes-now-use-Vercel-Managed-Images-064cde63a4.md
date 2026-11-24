---
title: "All Sandbox runtimes now use Vercel Managed Images"
source: "Vercel News"
category: "行业资讯"
score: 64
published: "2026-11-25T02:00:00+08:00"
link: "https://vercel.com/changelog/all-sandbox-runtimes-now-use-vercel-managed-images"
tags: ["Vercel Sandbox", "托管镜像", "Claude Code"]
---

# All Sandbox runtimes now use Vercel Managed Images

Vercel Sandbox全部运行时切换至Vercel托管镜像，通用镜像内置Node、Python及Claude Code等编码Agent。

[阅读原文](https://vercel.com/changelog/all-sandbox-runtimes-now-use-vercel-managed-images)

## 内容

All [Vercel Sandbox](https://vercel.com/sandbox) runtimes now use Vercel Managed Images (VMIs).

Legacy runtimes, such as `node22`, now use the open-source images in the [vercel/sandbox repository](https://github.com/vercel/sandbox), distributed through Vercel Container Registry (VCR). Sandboxes created with these now come with 64 GB of storage and use the same infrastructure as sandboxes powered by VCR.

The universal image is released nightly, and rolling tags such as `latest` pick up operating system, dependency, and coding agent updates. Pin an image digest when you need a reproducible environment.

Sandboxes created with version 3 or later of the JavaScript Sandbox SDK use `vercel/sandbox/universal:latest` by default. The universal image includes Node.js, Python, coding agents such as Claude Code and Pi, and common utilities. You can pull it at `vcr.vercel.com/vercel/sandbox/universal:latest`.

Learn more in the [Sandbox documentation](https://vercel.com/docs/sandbox).

[Read more](https://vercel.com/changelog/all-sandbox-runtimes-now-use-vercel-managed-images)
