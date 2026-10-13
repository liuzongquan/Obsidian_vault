---
title: "llm-gemini 0.35"
source: "Simon Willison's Weblog"
category: "人工智能"
score: 74
published: "2026-10-14T06:28:54+08:00"
link: "https://simonwillison.net/2026/Oct/13/llm-gemini/"
tags: ["Gemini 4 Argon", "llm-gemini", "定价"]
---

# llm-gemini 0.35

llm-gemini 0.35 新增对 Gemini 4 Argon 的支持，该模型输入2美元、输出10美元每百万token，12月1日起价格翻倍。

[阅读原文](https://simonwillison.net/2026/Oct/13/llm-gemini/)

## 内容

**Release:** [llm-gemini 0.35](https://github.com/simonw/llm-gemini/releases/tag/0.35)

I added support to [llm-gemini](https://github.com/simonw/llm-gemini) for the [new Gemini 4 Argon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-argon/) model, made available today via the Gemini API and for customers of their $100/month subscription plan.

Here are [the low, medium and high pelicans](https://tools.simonwillison.net/markdown-svg-renderer?url=https%3A%2F%2Fgist.github.com%2Fsimonw%2Fd741e4420dea14c460f0108ac22dbc26). As expected, they are all excellent: Gemini has a track record of producing great SVGs, and are the only lab where I know their [staff have invested in SVG specifically](https://twitter.com/sunjiao123sun_/status/2024555516551372920) (and who have [boasted about their pelicans](https://simonwillison.net/2026/Feb/19/gemini-31-pro/#jeff-dean) before.)

Here's the "high" illustration, which cost me 17.166 cents:

![Stylish, accurate bicycle frame. Fish in the basket. Snazzy scarf. Feet on either side of the frame touching the pedals. Spokes, a little hat, a good beak and pouch, a somewhat fierce expression.](https://static.simonwillison.net/static/2026/gemini-4-argon-high.webp)

The pricing is interesting. At launch, Argon is $2/million input and $10/million output - the same price as GPT-6 Sol, half the price of Claude Opus 5.5 and 1/5th the price of Claude Fable 5.1 and GPT-6 Astra.

But on December 1st Argon is set to double in price - so it will be the same price as Opus 5.5.

Prices like this aren't really comparable these days since what really matters is how many tokens a model takes to achieve a goal within an agentic harness.

One useful clue for that comes from Artificial Analysis, who publish [the total cost to run their benchmark](https://artificialanalysis.ai/#total-cost-tabs) using each model. Argon is looking very good there - costing $2,407 to run the benchmark, putting it close to GLM-5.3 and significantly cheaper than OpenAI, Anthropic, and Meta's latest models.

When the price doubles it will still be a little cheaper than GPT-6 Astra.

![Screenshot of a stacked bar chart from Artificial Analysis comparing dollar costs for 14 AI models, sorted from lowest to highest, with bars colored by provider, the provider's logo beneath each bar and angled model names along the bottom. Logo at top right: Artificial Analysis. A hover tooltip pointing at the Gemini 4 Argon bar reads: Gemini 4 Argon (High), $2,407, Output $313, Reasoning $815, Cache Write $897, Cache Read $264, Non-Cache Input $118, Click for more info. Bars from left to right, with the total above each bar and some segment values printed inside: Qwen3.8 27B (xhigh), $1,336, Alibaba logo; Mistral Large 4 Preview, $1,607, Mistral logo; Gemini 3.8 Flash (high), $1,623, Google logo; Muse Spark 1.3 (max), $2,000, segment $769, Meta logo; Gemini 4 Argon (high), $2,407, segments $815 and $897, Google logo; GLM-5.3 (max), $2,503, segment $790, Z.ai logo; Kimi K3 (max), $3,658, Kimi logo; Qwen3.8 Max (0902), $4,935, segments $893 and $1,441, Alibaba logo; Grok 4.7 (xhigh), $4,967, segments $1,861 and $1,618, xAI logo; GPT-6 Astra (max), $5,324, segments $778 and $978, OpenAI logo; Muse Wonder (max), $5,733, segment $1,748, Meta logo; Claude Sonnet 5.5 (max with fallback), $7,260, segments $1,216 and $1,815, Anthropic logo; Claude Opus 5.5 (max with fallback), $8,708, segment $921, Anthropic logo; Claude Fable 5.1 (max with fallback), $13,129, segment $7,219, Anthropic logo.](https://static.simonwillison.net/static/2026/gemini-4-argon-artificial-analysis.webp)

(I [used ChatGPT to edit that chart](https://chatgpt.com/share/6acebe13-5378-83e8-bf2f-9f4d05b206f4)! The data is all correct, I checked - I needed to get that Gemini 4 Argon info box to display without overlapping the other numbers.)

Tags: [google](https://simonwillison.net/tags/google), [ai](https://simonwillison.net/tags/ai), [generative-ai](https://simonwillison.net/tags/generative-ai), [llms](https://simonwillison.net/tags/llms), [llm](https://simonwillison.net/tags/llm), [gemini](https://simonwillison.net/tags/gemini), [llm-pricing](https://simonwillison.net/tags/llm-pricing), [pelican-riding-a-bicycle](https://simonwillison.net/tags/pelican-riding-a-bicycle), [llm-release](https://simonwillison.net/tags/llm-release)
