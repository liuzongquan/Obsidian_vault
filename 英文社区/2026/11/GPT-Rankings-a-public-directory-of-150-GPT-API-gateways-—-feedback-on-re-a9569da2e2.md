---
title: "GPT-Rankings: a public directory of 150 GPT API gateways — feedback on reproducible evaluations"
source: "Hugging Face Forums"
category: "英文社区"
score: 62
published: "2026-11-18T15:54:11+08:00"
link: "https://discuss.huggingface.co/t/gpt-rankings-a-public-directory-of-150-gpt-api-gateways-feedback-on-reproducible-evaluations/192020"
tags: ["GPT-Rankings", "API网关", "可复现评测"]
---

# GPT-Rankings: a public directory of 150 GPT API gateways — feedback on reproducible evaluations

作者发布收录150个第三方GPT API网关的目录，并征集如何让网关评测可复现、可审计的反馈。

[阅读原文](https://discuss.huggingface.co/t/gpt-rankings-a-public-directory-of-150-gpt-api-gateways-feedback-on-reproducible-evaluations/192020)

## 内容

I’m helping share GPT-Rankings and collect feedback on how to make its evaluations reproducible. The repository indexes 150 third-party GPT API gateways as of November 17, 2026. It records advertised price multipliers and project-reported test pass rates. It is a directory, not an official provider endorsement or a way to authenticate which model served a request.

The current README describes evaluation dimensions but does not publish a full test suite or per-run traces. That makes it difficult to tell whether a score reflects model behavior, gateway settings, truncation, or transient reliability problems. I’d like feedback on a minimal record that another developer could independently repeat:

* **Test setup:** UTC timestamp, task ID and prompt hash, advertised model ID, request settings, number of trials, and whether streaming was used.
* **Observations:** task result against a published rubric, finish reason, latency, retry count, and reported usage or billing. Keep these separate from any inference about model identity.
* **Privacy:** use synthetic prompts and redact credentials, personal data, internal endpoints, and request IDs before sharing logs.

What would you add to make a single gateway comparison independently auditable? Would you report repeatability across time windows separately from accuracy?

Repository and methodology summary: <https://github.com/lmdk321321/GPT-Rankings>

2 posts - 2 participants

[Read full topic](https://discuss.huggingface.co/t/gpt-rankings-a-public-directory-of-150-gpt-api-gateways-feedback-on-reproducible-evaluations/192020)
