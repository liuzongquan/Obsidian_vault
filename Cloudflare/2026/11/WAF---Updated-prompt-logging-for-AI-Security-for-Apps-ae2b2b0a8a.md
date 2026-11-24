---
title: "WAF - Updated prompt logging for AI Security for Apps"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 72
published: "2026-11-24T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-11-24-ai-security-prompt-logging/"
tags: ["Cloudflare", "prompt日志", "AI安全"]
---

# WAF - Updated prompt logging for AI Security for Apps

Cloudflare更新AI Security for Apps的提示词日志方式，通过payload logging与cf.llm.prompt字段记录提示内容。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-11-24-ai-security-prompt-logging/)

## 内容

To log prompt content for AI Security for Apps, configure [payload logging](https://developers.cloudflare.com/waf/payload-logging/configure-api/) and use a WAF custom rule that references a field with the `cf.llm.prompt` prefix.

When a custom rule matches, payload logging stores the extracted prompt. If no prompt is extracted and analysis falls back to the full request body, payload logging stores the full request body.

This workflow replaces the previous AI Security Log Mode Ruleset procedure. For more information, refer to [Log prompts for matching rules](https://developers.cloudflare.com/waf/detections/ai-security-for-apps/get-started/#7-optional-log-prompts-for-matching-rules).
