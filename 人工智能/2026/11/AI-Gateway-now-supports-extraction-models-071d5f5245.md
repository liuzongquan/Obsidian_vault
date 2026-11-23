---
title: "AI Gateway now supports extraction models"
source: "Vercel News"
category: "人工智能"
score: 76
published: "2026-11-23T13:00:00+08:00"
link: "https://vercel.com/changelog/ai-gateway-now-supports-extraction-models"
tags: ["AI Gateway", "Extract-1", "结构化抽取"]
---

# AI Gateway now supports extraction models

Vercel AI Gateway 新增抽取模型支持，首发 ScaleDown Extract-1，可从文本、图片和 PDF 中抽取字段并返回置信度。

[阅读原文](https://vercel.com/changelog/ai-gateway-now-supports-extraction-models)

## 内容

[Extraction models](https://vercel.com/docs/ai-gateway/modalities/extraction) are now on AI Gateway. They find specific details in the content you provide, such as an invoice number or contact names, and return them as separate fields your code can use.

[ScaleDown Extract-1](https://vercel.com/ai-gateway/models/extract-1) is the first available extraction model. It extracts text values or lists of text values from text, images, and PDFs. You can use it to process invoices, contracts, and other records.

Extraction is currently available through the AI SDK only. With `ai@7.0.176` or later, use `experimental_extract` and the model ID `scaledown/extract-1`:

Each key in `fields` has an entry in `result.answers`. If a field is not found, its `value` is `null`. Extract-1 returns confidence scores from 0 to 1 for matches, including individual list items, so you can flag uncertain results for review. For text input, it can also return character offsets showing where a match appears.

To extract from a PDF or image, pass it as a file part in `state`:

Extraction requests appear in [AI Gateway logs](https://vercel.com/docs/ai-gateway/observability-and-spend/logs) and spend tracking. See the [extraction quickstart](https://vercel.com/docs/ai-gateway/getting-started/extraction) for setup and authentication.

[Read more](https://vercel.com/changelog/ai-gateway-now-supports-extraction-models)
