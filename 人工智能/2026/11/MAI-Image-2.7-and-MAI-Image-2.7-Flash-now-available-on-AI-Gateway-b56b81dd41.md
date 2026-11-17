---
title: "MAI-Image-2.7 and MAI-Image-2.7-Flash now available on AI Gateway"
source: "Vercel News"
category: "人工智能"
score: 72
published: "2026-11-17T08:00:00+08:00"
link: "https://vercel.com/changelog/mai-image-2-7-and-mai-image-2-7-flash-now-available-on-ai-gateway"
tags: ["MAI-Image-2.7", "图像生成", "透明背景"]
---

# MAI-Image-2.7 and MAI-Image-2.7-Flash now available on AI Gateway

微软MAI-Image-2.7与Flash版在Vercel AI Gateway公测，最大输出提升至2048x2048并支持透明背景与多参考图编辑。

[阅读原文](https://vercel.com/changelog/mai-image-2-7-and-mai-image-2-7-flash-now-available-on-ai-gateway)

## 内容

Microsoft’s [MAI-Image-2.7](https://vercel.com/ai-gateway/models/mai-image-2.7) and [MAI-Image-2.7-Flash](https://vercel.com/ai-gateway/models/mai-image-2.7-flash) are now available in public preview on [AI Gateway](https://vercel.com/ai-gateway). Both increase the maximum output size to 2048 x 2048 pixels and add transparent backgrounds for generated and edited images.

Generate images from text or edit existing images with one AI Gateway API key, without a Microsoft account. Both models support photorealistic images, text rendering, and targeted edits to products, portraits, and layouts. Use up to five reference images to guide edits or combine subjects.

* **MAI-Image-2.7** (`microsoft/mai-image-2.7`): for final assets where image quality is the priority
* **MAI-Image-2.7-Flash** (`microsoft/mai-image-2.7-flash`): for faster, lower-cost generation when exploring prompts or creating variations

Set the `AI_GATEWAY_API_KEY` environment variable, then use either model ID with [AI SDK 6 or later](https://vercel.com/docs/ai-gateway/modalities/image-generation/ai-sdk). To generate a transparent PNG, set `providerOptions.azure.background` to `'transparent'`:

To edit an image, provide it as a reference and describe what to change:

You can also generate and edit images from the terminal with the [AI CLI](https://github.com/vercel-labs/ai-cli), using the same API key and model IDs:

Try [MAI-Image-2.7](https://vercel.com/ai-gateway/models/mai-image-2.7) or [MAI-Image-2.7-Flash](https://vercel.com/ai-gateway/models/mai-image-2.7-flash) in the model playground, or follow the [image generation guide](https://vercel.com/docs/ai-gateway/modalities/image-generation).

[Read more](https://vercel.com/changelog/mai-image-2-7-and-mai-image-2-7-flash-now-available-on-ai-gateway)
