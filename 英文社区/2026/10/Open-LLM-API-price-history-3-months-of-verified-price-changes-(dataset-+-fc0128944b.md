---
title: "Open LLM API price history: 3 months of verified price changes (dataset + calculator Space)"
source: "Hugging Face Forums"
category: "英文社区"
score: 74
published: "2026-10-30T00:25:31+08:00"
link: "https://discuss.huggingface.co/t/open-llm-api-price-history-3-months-of-verified-price-changes-dataset-calculator-space/191216"
tags: ["LLM API价格", "数据集", "价格变动日志"]
---

# Open LLM API price history: 3 months of verified price changes (dataset + calculator Space)

社区维护约 100 个模型 API 价格数据集，记录近三个月涨价降价与模型上下架变动。

[阅读原文](https://discuss.huggingface.co/t/open-llm-api-price-history-3-months-of-verified-price-changes-dataset-calculator-space/191216)

## 内容

We maintain an open dataset of LLM API list prices (about 100 models) where every row links to the provider’s official pricing page and carries the date it was verified. Since July we also log every change, so here is what moved in the last three months.

**Price cuts**

* Mistral Large: input $2 → $0.50, output $6 → $1.50 per 1M tokens (−75%)
* Gemini 3.6 Flash: input $1.50 → $0.75, output $7.50 → $3.75 (−50%)
* GPT-5.6 Sol: input $5 → $4, output $30 → $20
* Claude Sonnet 5.5: cache reads $0.20 → $0.10 (from Oct 7)

**Price increases**

* Mistral Large 4: input $0.68 → $1.36, output $2.09 → $4.18 (observed Oct 21)
* DeepSeek V4 moved to weekday peak / off-peak pricing on Aug 16

**Churn:** 22 new models in September and October, 16 deprecation and retirement notices.

**Try it:** the [LLM API Pricing Calculator Space](https://huggingface.co/spaces/aicostbudget-ai/llm-api-pricing-calculator) has a price table, a monthly cost estimate for your token volumes, and the change log. It loads the data live, so it stays current.

**Use the data:** current prices are in [aicostbudget-ai/ai-api-pricing](https://huggingface.co/datasets/aicostbudget-ai/ai-api-pricing); the history (dated snapshots and change events) is in `aicostbudget-ai/llm-api-price-history`:

```
from datasets import load_dataset
changes = load_dataset("aicostbudget-ai/llm-api-price-history", "price_changes", split="train").to_pandas()
print(changes[changes["change_type"] == "price_update"])
```

In the snapshots, each change is labeled either as a provider price change (with its event) or as a correction on our side, so dataset fixes don’t show up as fake market moves.

**How the prices are verified:** prices are only accepted from the provider’s own pricing page, docs, API or announcement; third-party aggregators are never used as evidence. Each release captures the source passage, validates the schema and tiers, and is rehearsed against the website and the Hugging Face export before publishing. Unknown prices stay empty, never zero.

Feedback welcome: which providers or pricing modes (batch, caching, long context) should we cover next, and is a price you rely on missing or wrong?

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/open-llm-api-price-history-3-months-of-verified-price-changes-dataset-calculator-space/191216)
