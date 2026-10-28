---
title: "Vercel Container Registry now supports 2 GB compressed image layers"
source: "Vercel News"
category: "人工智能"
score: 62
published: "2026-10-28T17:32:00+08:00"
link: "https://vercel.com/changelog/vercel-container-registry-now-supports-2-gb-compressed-image-layers-new"
tags: ["容器镜像", "Vercel Registry"]
---

# Vercel Container Registry now supports 2 GB compressed image layers

Vercel 容器仓库单层压缩镜像上限从 500MB 提升至 2GB，总镜像上限仍为 15GB。

[阅读原文](https://vercel.com/changelog/vercel-container-registry-now-supports-2-gb-compressed-image-layers-new)

## 内容

[Vercel Container Registry](https://vercel.com/docs/container-registry) now supports up to 2 GB per compressed image layer, up from 500 MB, allowing larger layers to be pushed without splitting them. The total image size limit remains 15 GB.

The higher layer limit is useful for images with large toolchains or dependency sets, such as custom [Vercel Sandbox](https://vercel.com/docs/sandbox/concepts/images) environments for coding-agent evaluations.

With Docker and the [Vercel CLI](https://vercel.com/docs/cli) installed, run these commands from the directory containing your Dockerfile:

Read the [Vercel Container Registry getting-started guide](https://vercel.com/docs/container-registry/getting-started) to build, push, and pull your first container image.

[Read more](https://vercel.com/changelog/vercel-container-registry-now-supports-2-gb-compressed-image-layers-new)
