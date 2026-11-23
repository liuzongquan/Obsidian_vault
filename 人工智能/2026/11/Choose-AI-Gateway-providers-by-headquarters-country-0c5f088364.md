---
title: "Choose AI Gateway providers by headquarters country"
source: "Vercel News"
category: "人工智能"
score: 71
published: "2026-11-23T08:00:00+08:00"
link: "https://vercel.com/changelog/choose-ai-gateway-providers-by-headquarters-country"
tags: ["AI Gateway", "供应商总部", "合规定向"]
---

# Choose AI Gateway providers by headquarters country

Vercel AI Gateway 支持按供应商总部所在国做白名单或黑名单，限制请求只发往指定国家的 AI 供应商。

[阅读原文](https://vercel.com/changelog/choose-ai-gateway-providers-by-headquarters-country)

## 内容

[Provider headquarters](https://vercel.com/docs/ai-gateway/security-and-compliance/provider-headquarters) sends your [AI Gateway](https://vercel.com/ai-gateway) requests only to providers headquartered in countries you choose, so you can meet compliance and procurement rules about where your AI vendors are located.

You can configure provider headquarters to be an allowlist of the countries to use, or a denylist of the countries to block. AI Gateway skips providers in blocked countries and routes requests to the rest of the list, so a model stays accessible as long as it is available in one of its allowed provider locations.

Use provider headquarters with [regional hosting](https://vercel.com/docs/ai-gateway/security-and-compliance/regional-hosting) and [regional inference](https://vercel.com/docs/ai-gateway/security-and-compliance/regional-inference) to control where a request is received, where the model runs, and who runs it.

## Set provider headquarters for your team

Pro and Enterprise customers can apply their provider headquarters list to every AI Gateway request across their team. Configure the list in [AI Gateway settings](https://vercel.com/d?to=%2F%5Bteam%5D%2F%7E%2Fai-gateway%2Fsettings&title=AI+Gateway+Settings).

Provider headquarters settings are applied automatically as AI Gateway adds models and providers. Providers without a headquarters country on record never receive your requests.

## Set provider headquarters per request

On any plan, set `headquarters` in the gateway [provider options](https://vercel.com/docs/ai-gateway/models-and-providers/provider-options) to restrict a single request. Pass country codes for an allowlist, or prefix every code with `!` for a denylist, as in `['!US']`. If your team has a list, a request can only narrow it.

In the examples below, requests are only sent to providers based in the US and Germany:

Both settings filter providers, so a model stays available as long as one of its providers is based in an allowed country. If no provider is available in an allowed country, AI Gateway tries your fallback models. If no fallback models are available in allowed countries, or if no fallback models are configured, the request will fail without trying to route to providers in other locations.

Read the [provider headquarters documentation](https://vercel.com/docs/ai-gateway/security-and-compliance/provider-headquarters#pricing) for the countries supported, pricing and setup details.

[Read more](https://vercel.com/changelog/choose-ai-gateway-providers-by-headquarters-country)
