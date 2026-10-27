---
title: "GPT-6.1 Terra"
source: "Simon Willison's Weblog"
category: "综合"
score: 85
published: "2026-10-27T07:53:07+08:00"
link: "https://simonwillison.net/2026/Oct/26/gpt-61-terra/"
tags: ["GPT-6.1 Terra", "电脑操作", "视觉推理"]
---

# GPT-6.1 Terra

Simon Willison 解读 OpenAI 新模型 GPT-6.1 Terra，其主打视觉推理与电脑操作，定位中端介于 Sol 与 Luna 之间。

[阅读原文](https://simonwillison.net/2026/Oct/26/gpt-61-terra/)

## 内容

**[GPT-6.1 Terra](https://openai.com/index/introducing-gpt-6-1-terra/)**

It's always interesting to note which aspects of a new model are emphasized in the release announcement.

In the case of GPT-6.1 Terra, OpenAI went with visual reasoning and computer use:

> We’re introducing **GPT-6.1 Terra**, a fast, efficient model that combines detailed visual reasoning and precise computer use alongside clearer, more natural writing. A significant step up from GPT‑5.6 Terra, it excels at the communication and computer-based tasks that fill the workday, from drafting proposals and interpreting technical drawings to filling out forms and editing videos.

Terra sits in the same position as Sonnet in the Anthropic model collection - not the cheapest or the most expensive, making it harder to decide when to use it.

Computer use is a good example of a task that benefits from a less expensive model, since you might put it to work on automated, repetitive tasks.

OpenAI's Ted Sanders provided some useful advice in [a comment](https://news.ycombinator.com/item?id=50248124#50249160) on Hacker News:

> In the case of GPT-6.1 Terra, I'd say Terra is probably better than Astra and Sol at technical communication, similar on vision and computer use (but much faster!), and a bit worse on most other things. For API developers, it's a nice midrange option if you want something cheaper than Sol but a lot smarter than Luna (especially for vision / computer use / communication). For subscribers, it's not a bombshell release - if you're hitting usage limits, maybe it helps you go a bit further, and if you want clearer communication or faster computer use, it can be a nice option to select.

Here are [the pelicans](https://tools.simonwillison.net/markdown-svg-renderer?url=https%3A%2F%2Fgist.github.com%2Fsimonw%2F855d951d12c68eccca5374cd7d4f834e) for the different reasoning levels. This pelican [for "max"](https://tools.simonwillison.net/markdown-svg-renderer?url=https%3A%2F%2Fgist.github.com%2Fsimonw%2F855d951d12c68eccca5374cd7d4f834e#reasoning-2) cost [11.3161 cents](https://www.llm-prices.com/#it=16&ot=22629&sel=gpt-6.1-terra) and took 4 minutes and 11 seconds:

![It's a good pelican and a good bicycle - correctly shaped frame, feet n pedals either side of the frame, has the same color scheme as the others in the GPT-6 and GPT-6.1 families.](https://static.simonwillison.net/static/2026-10-26/terra-max.webp)

Here's [a new comparison grid](https://static.simonwillison.net/static/2026/openai-pelicans-october-2026.html) showing pelicans for every reasoning level of OpenAI's current frontier lineup: GPT-6 Astra, GPT-6.1 Sol, GPT-6.1 Terra, and GPT-6 Luna.

GPT-6.1 Terra is priced at $1/million input tokens and $5/million output - almost half the price of GPT-5.6 Terra and GPT-6.1 Sol, and around 10x the price of GPT-6 Luna.

Via [Hacker News](https://news.ycombinator.com/item?id=50248124)

Tags: [ai](https://simonwillison.net/tags/ai), [openai](https://simonwillison.net/tags/openai), [generative-ai](https://simonwillison.net/tags/generative-ai), [llms](https://simonwillison.net/tags/llms), [llm-pricing](https://simonwillison.net/tags/llm-pricing), [pelican-riding-a-bicycle](https://simonwillison.net/tags/pelican-riding-a-bicycle), [llm-release](https://simonwillison.net/tags/llm-release), [gpt](https://simonwillison.net/tags/gpt)
