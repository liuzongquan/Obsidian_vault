---
title: "Responses API rejects HTTP payloads larger than 100 KiB, preventing large-context Codex usage"
source: "Hugging Face Forums"
category: "英文社区"
score: 62
published: "2026-12-01T12:24:00+08:00"
link: "https://discuss.huggingface.co/t/responses-api-rejects-http-payloads-larger-than-100-kib-preventing-large-context-codex-usage/192907"
tags: ["Responses API", "100KiB限制", "Codex"]
---

# Responses API rejects HTTP payloads larger than 100 KiB, preventing large-context Codex usage

用户反馈HF Responses API请求体超过100KiB返回413，限制大上下文模型在Codex中的使用。

[阅读原文](https://discuss.huggingface.co/t/responses-api-rejects-http-payloads-larger-than-100-kib-preventing-large-context-codex-usage/192907)

## 内容

Endpoint: `https://router.huggingface.co/v1/responses`

Model: `zai-org/GLM-5.3-Flash`

The Responses API appears to enforce the default Express body-parser request size limit of 100 KiB.

Reproduction using a minimal valid JSON request padded with trailing whitespace:

* 96 KiB: HTTP 200
* 99 KiB: HTTP 200
* 100 KiB: HTTP 200
* 101 KiB: HTTP 413

Error: `PayloadTooLargeError: request entity too large`

Stack trace references raw-body 2.5.2, body-parser 1.20.3 and Express 4.21.2.

Since the padding does not increase the model’s token context, this appears to be an HTTP request-body restriction rather than a model context restriction.

This prevents effective use of large-context models with Codex, especially when using tool calls, source files and conversation history.

Could the request-body limit be increased to accommodate the advertised context windows, or could the supported HTTP payload limit be documented?

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/responses-api-rejects-http-payloads-larger-than-100-kib-preventing-large-context-codex-usage/192907)
