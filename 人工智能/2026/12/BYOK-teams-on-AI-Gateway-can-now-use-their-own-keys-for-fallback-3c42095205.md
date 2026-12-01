---
title: "BYOK teams on AI Gateway can now use their own keys for fallback"
source: "Vercel News"
category: "人工智能"
score: 70
published: "2026-12-01T16:00:00+08:00"
link: "https://vercel.com/changelog/byok-teams-on-ai-gateway-can-now-use-their-own-keys-for-fallback"
tags: ["AI Gateway", "BYOK", "回退策略"]
---

# BYOK teams on AI Gateway can now use their own keys for fallback

Vercel AI Gateway允许BYOK团队关闭回退到Vercel密钥，所有失败重试仅走自有密钥。

[阅读原文](https://vercel.com/changelog/byok-teams-on-ai-gateway-can-now-use-their-own-keys-for-fallback)

## 内容

Teams that bring their own provider keys (BYOK) on [AI Gateway](https://vercel.com/docs/ai-gateway) can now fall back to their own keys instead of Vercel keys.

By default, if a request on your provider keys fails, AI Gateway retries it on Vercel keys. You can now turn off fallback to Vercel keys so that failed requests retry only on your own keys.

You can now choose to use your own keys for fallback requests.

For teams with strict compliance requirements, such as HIPAA, or provider agreements that keep all usage on their own accounts, this lets them use AI Gateway as one API across every provider, without sending a single request through Vercel keys.

When you turn off fallback to Vercel keys, AI Gateway will try your keys for the model's other providers, then any fallback models you've configured (also on your own keys). If no provider can serve it, the request fails.

To turn fallback to Vercel keys off, navigate to your AI Gateway Settings in the dashboard, turn off **Fallback to Vercel Keys** and select **Disable Fallback**.

Using your own keys for fallback requests requires purchased credits and a positive balance, and AI Gateway charges $0.20 per 1,000 successful requests served by your keys or private models, including successful fallback requests. Gateway tools such as web search are not available with fallback off.

See the [BYOK documentation](https://vercel.com/docs/ai-gateway/authentication-and-byok/byok#turn-off-fallback-to-vercel-keys) to learn more.

[Read more](https://vercel.com/changelog/byok-teams-on-ai-gateway-can-now-use-their-own-keys-for-fallback)
