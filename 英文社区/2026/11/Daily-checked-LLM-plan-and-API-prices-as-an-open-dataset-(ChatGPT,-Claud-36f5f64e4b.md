---
title: "Daily-checked LLM plan and API prices as an open dataset (ChatGPT, Claude, Gemini, Grok)"
source: "Hugging Face Forums"
category: "英文社区"
score: 60
published: "2026-11-13T01:05:29+08:00"
link: "https://discuss.huggingface.co/t/daily-checked-llm-plan-and-api-prices-as-an-open-dataset-chatgpt-claude-gemini-grok/191786"
tags: ["LLM价格数据集", "API定价", "CC BY 4.0"]
---

# Daily-checked LLM plan and API prices as an open dataset (ChatGPT, Claude, Gemini, Grok)

开发者发布每日校验的 ChatGPT、Claude、Gemini、Grok 订阅与 API 价格开放数据集。

[阅读原文](https://discuss.huggingface.co/t/daily-checked-llm-plan-and-api-prices-as-an-open-dataset-chatgpt-claude-gemini-grok/191786)

## 内容

I built a small dataset of subscription plan, team-seat and API token prices for ChatGPT (OpenAI), Claude (Anthropic), Gemini (Google) and Grok (xAI), and put it on the Hub: [geekindata/ai-plan-and-api-prices · Datasets at Hugging Face](https://huggingface.co/datasets/geekindata/ai-plan-and-api-prices)

How it works:

* Every row comes from the vendor’s own pricing or help page and carries the source URL, a status field and a verifiedOn date.
* A script re-reads those pages once a day. Numbers a vendor doesn’t publish are marked Not published, never stored as zero.
* API rates are per 1M tokens, with cached-input rates where the vendor lists them.

Files: plans (consumer plans with price, annual price and usage notes), team plans, and API prices, as CSV and JSON. The data is CC BY 4.0.

What it doesn’t do: it doesn’t rank model quality or speed, and it doesn’t cover Copilot, Perplexity or other apps.

The Hub snapshot is from 11 Nov 2026. The daily-updated files and a human-readable comparison are on the site I run, [AI Price Data (Nov 2026): JSON & CSV, CC BY 4.0](https://ai.geekindata.com/data) , and the collection method is described on the site’s methodology page.

Feedback on the schema is welcome, especially if a field would make it easier to use in notebooks or eval cost estimates.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/daily-checked-llm-plan-and-api-prices-as-an-open-dataset-chatgpt-claude-gemini-grok/191786)
