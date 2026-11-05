---
title: "LLM API prices in October: Gemini doubling in Dec/Jan, Gemini 2.5 rerouted Dec 1, Mistral Large 4 up then down"
source: "Hugging Face Forums"
category: "英文社区"
score: 72
published: "2026-11-05T21:51:12+08:00"
link: "https://discuss.huggingface.co/t/llm-api-prices-in-october-gemini-doubling-in-dec-jan-gemini-2-5-rerouted-dec-1-mistral-large-4-up-then-down/191463"
tags: ["Gemini涨价", "API定价", "模型下线"]
---

# LLM API prices in October: Gemini doubling in Dec/Jan, Gemini 2.5 rerouted Dec 1, Mistral Large 4 up then down

汇总十月已验证的 LLM API 价格变动，含 Gemini 4 Argon 与 3.6/3.8 Flash 涨价、Gemini 2.5 请求重路由及 Mistral Large 4 调价。

[阅读原文](https://discuss.huggingface.co/t/llm-api-prices-in-october-gemini-doubling-in-dec-jan-gemini-2-5-rerouted-dec-1-mistral-large-4-up-then-down/191463)

## 内容

Follow-up to [last month’s post](https://discuss.huggingface.co/t/open-llm-api-price-history-3-months-of-verified-price-changes-dataset-calculator-space/191216). Every item below is a row in our open price-change log, checked against the provider’s official pricing or deprecation page.

**Price increases already announced (not applied yet)**

* Gemini 4 Argon: input $2 → $4, output $10 → $20 per 1M tokens from **Dec 1**
* Gemini 3.6 Flash and Gemini 3.8 Flash: input $0.75 → $1.50, output $3.75 → $7.50 from **Jan 1, 2027**

If you budget for next quarter on Gemini, use the new numbers. Worked examples of what the increase does to a monthly bill: [Gemini API price increase](https://aicostbudget.com/en/blog/gemini-api-price-increase-2026?utm_source=huggingface&utm_medium=referral&utm_campaign=hf_posts&utm_content=2026-11-05).

**Gemini 2.5 gets rerouted on Dec 1**  
Google lists Dec 1 as the earliest shutdown date. From then, requests to `gemini-2.5-flash` are routed to Gemini 3.5 Flash-Lite and `gemini-2.5-pro` to Gemini 3.8 Flash, billed at the new model’s rates. For 2.5 Pro users that’s cheaper ($1.25/$10 → $0.75/$3.75) until the 3.8 Flash increase on Jan 1. Output quality and behavior will change either way, so test before it happens to you.

**Mistral Large 4: up, then down**  
It launched in preview on Oct 6 at a 50% launch discount ($0.68 / $2.09). When that ended we saw $1.36 / $4.18 (Oct 21). On Oct 31 the list price dropped to $0.70 / $2.10, about where the discount was.

**Smaller changes**

* Claude Sonnet 5.5 cache reads $0.20 → $0.10 (from Oct 7); everything else unchanged
* Gemini 3.8 Flash TTS and Flash-Lite TTS: cached input price no longer listed
* Deprecated: GPT-5.1, tts-1 / tts-1-hd, Gemini 3.5 Flash and 3.7 Flash, Kimi K2.6 and K2.7 Code

**New models (per 1M tokens, input / output)**

* GPT-6.1 Terra (Oct 26): $1 / $5
* Claude Haiku 5.5 (Oct 7): $0.10 / $0.50
* Gemini 4 Argon GA (Oct 13): $2 / $10 until Dec 1
* Kimi K3.1 Pro (Oct 23): $2 / $10, highspeed variant $4 / $20

We also added Qwen, Meta Muse, Amazon Nova, Perplexity Sonar and Z.ai GLM, so the dataset now covers 134 models from 16 providers.

**Where to look**

* The [LLM API Pricing Calculator Space](https://huggingface.co/spaces/aicostbudget-ai/llm-api-pricing-calculator) shows current prices, a monthly cost estimate and this change log. It loads the data live.
* Scheduled changes and deprecations across all providers, newest first: [model price monitor](https://aicostbudget.com/en/model-price-monitor?utm_source=huggingface&utm_medium=referral&utm_campaign=hf_posts&utm_content=2026-11-05).
* The raw events are in [aicostbudget-ai/llm-api-price-history](https://huggingface.co/datasets/aicostbudget-ai/llm-api-price-history) (`price_changes` config); scheduled increases have `change_type == "scheduled_price_change"`.

If a price you pay doesn’t match what’s in there, reply here and we’ll check it.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/llm-api-prices-in-october-gemini-doubling-in-dec-jan-gemini-2-5-rerouted-dec-1-mistral-large-4-up-then-down/191463)
