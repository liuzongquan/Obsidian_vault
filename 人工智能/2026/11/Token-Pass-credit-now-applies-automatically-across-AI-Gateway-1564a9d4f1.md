---
title: "Token Pass credit now applies automatically across AI Gateway"
source: "Vercel News"
category: "人工智能"
score: 62
published: "2026-11-06T09:00:00+08:00"
link: "https://vercel.com/changelog/token-pass-credit-now-applies-automatically-across-ai-gateway"
tags: ["Token Pass", "AI Gateway", "零数据留存"]
---

# Token Pass credit now applies automatically across AI Gateway

Vercel AI Gateway 的 Token Pass 额度自动适用于 API Key、OIDC 与 fx 登录，用尽后可回落到团队额度。

[阅读原文](https://vercel.com/changelog/token-pass-credit-now-applies-automatically-across-ai-gateway)

## 内容

[Token Pass](https://vercel.com/docs/ai-gateway/token-pass) credit now applies automatically to included model usage through [AI Gateway](https://vercel.com/docs/ai-gateway), whether a request authenticates with an API key, OIDC token, or [fx](https://fx.sh/) login. No dedicated Token Pass API key is required, though you can still create one from the dashboard or the CLI for keys scoped only to featured models and providers.

When Token Pass credit runs out for the billing period, requests from a standard key or OIDC token fall back to your team's AI Gateway credits. Token Pass keys still stop until the next billing period.

Requests served through the Token Pass provider remain [Zero Data Retention](https://vercel.com/docs/ai-gateway/security-and-compliance/zdr) (ZDR). Fallback requests follow your team's setting. With [team-wide ZDR](https://vercel.com/docs/ai-gateway/security-and-compliance/zdr) enabled, they route only to ZDR providers.

Available now for Token Pass subscribers on Pro teams. If you created a Token Pass key during setup, switch to a standard API key or OIDC token to get fallback. Learn more in the [Token Pass documentation](https://vercel.com/docs/ai-gateway/token-pass).

[Read more](https://vercel.com/changelog/token-pass-credit-now-applies-automatically-across-ai-gateway)
