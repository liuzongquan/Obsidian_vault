---
title: "Vercel Sandbox now supports Arm®"
source: "Vercel News"
category: "行业资讯"
score: 70
published: "2026-12-04T08:00:00+08:00"
link: "https://vercel.com/changelog/vercel-sandbox-now-supports-arm"
tags: ["Vercel", "arm64", "沙箱公测"]
---

# Vercel Sandbox now supports Arm®

Vercel Sandbox 在 iad1 区域公测支持 arm64，可直接运行 Arm 容器镜像。

[阅读原文](https://vercel.com/changelog/vercel-sandbox-now-supports-arm)

## 内容

[Vercel Sandbox](https://vercel.com/docs/sandbox) now supports `arm64` in public beta in the `iad1` region. You can use `linux/arm64` container images without cross-building for `amd64`, or run Arm-based binaries directly.

Pass `architecture: "arm64"` when creating a sandbox. The default stays `amd64` for compatibility.

The `universal`, `node`, `python`, and `ubuntu` [Vercel Managed Images](https://vercel.com/docs/sandbox/concepts/images#vercel-managed-images) now include `arm64` builds. To use your own image, build it for `linux/arm64` and push it to [Vercel Container Registry](https://vercel.com/docs/container-registry).

Update your [Sandbox SDK](https://vercel.com/docs/sandbox/sdk) or [CLI](https://vercel.com/docs/sandbox/sdk/cli) to the latest version.

Read the [architecture documentation](https://vercel.com/docs/sandbox/concepts/images#choose-a-cpu-architecture) to create your first `arm64` sandbox.

[Read more](https://vercel.com/changelog/vercel-sandbox-now-supports-arm)
