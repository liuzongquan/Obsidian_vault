---
title: "llm 0.37.2"
source: "Simon Willison's Weblog"
category: "综合"
score: 66
published: "2026-11-12T01:19:52+08:00"
link: "https://simonwillison.net/2026/Nov/11/llm/"
tags: ["llm 0.37.2", "API密钥泄露", "安全修复"]
---

# llm 0.37.2

Simon Willison发布llm 0.37.2，修复第三方OpenAI兼容端点上可能导致API密钥外泄的安全漏洞。

[阅读原文](https://simonwillison.net/2026/Nov/11/llm/)

## 内容

**Release:** [llm 0.37.2](https://github.com/simonw/llm/releases/tag/0.37.2)

Fixes a security issue reported by [Daniel de Araujo](https://github.com/BluePlexus) in [GHSA-v9h7-jj4g-f862](https://github.com/simonw/llm/security/advisories/GHSA-v9h7-jj4g-f862) and [GHSA-r639-rr7r-x72w](https://github.com/simonw/llm/security/advisories/GHSA-r639-rr7r-x72w).

LLM has a mechanism called [extra-openai-models.yaml](https://llm.datasette.io/en/stable/other-models.html#configure-an-openai-compatible-model) - now managed by the new-in-0.37 [llm openai endpoint add](https://llm.datasette.io/en/stable/other-models.html#openai-endpoint-add) command - for using LLM with OpenAI-compatible API endpoints from other providers.

Daniel reported two ways this could accidentally send your configured OpenAI API key to one of those providers: if the key named by `api_key_name` had never been stored, or if a `responses: true` model was run with `-o chat_completions 1`.

Tags: [projects](https://simonwillison.net/tags/projects), [security](https://simonwillison.net/tags/security), [llm](https://simonwillison.net/tags/llm), [releases](https://simonwillison.net/tags/releases)
