---
title: "Seedance 2.5 Flash now available on AI Gateway"
source: "Vercel News"
category: "人工智能"
score: 75
published: "2026-11-16T08:00:00+08:00"
link: "https://vercel.com/changelog/seedance-2-5-flash-now-available-on-ai-gateway"
tags: ["Seedance2.5", "AI Gateway", "视频生成"]
---

# Seedance 2.5 Flash now available on AI Gateway

ByteDance的Seedance 2.5 Flash上线Vercel AI Gateway，支持文本或参考生成带音频视频。

[阅读原文](https://vercel.com/changelog/seedance-2-5-flash-now-available-on-ai-gateway)

## 内容

ByteDance’s [Seedance 2.5 Flash](https://vercel.com/ai-gateway/models/seedance-2.5-flash) is now available on [AI Gateway](https://vercel.com/ai-gateway).

Seedance 2.5 Flash is a faster, lower-cost version of [Seedance 2.5](https://vercel.com/ai-gateway/models/seedance-2.5). The output is close to the standard model in human realism, reference-based editing, and prompt adherence.

Generate videos with synchronized audio from text prompts or image, video, and audio references. Clips can be 4 to 30 seconds long at up to 720p and 24 frames per second, in landscape, square, or portrait formats. You can also edit or extend existing videos, or provide images to set the first and last frames.

Use `bytedance/seedance-2.5-flash` with [AI SDK 7](https://ai-sdk.dev/docs/ai-sdk-core/video-generation) to generate a video with audio from a text prompt:

To guide generation with reference images and videos, pass their URLs in `inputReferences`. Images and videos are numbered separately in the prompt as `[Image 1]`, `[Video 1]`, and so on:

Try Seedance 2.5 Flash in the [model playground](https://vercel.com/ai-gateway/models/seedance-2.5-flash), or follow the [video generation quickstart](https://vercel.com/docs/ai-gateway/getting-started/video).

[Read more](https://vercel.com/changelog/seedance-2-5-flash-now-available-on-ai-gateway)
