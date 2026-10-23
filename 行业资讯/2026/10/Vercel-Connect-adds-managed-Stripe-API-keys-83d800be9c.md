---
title: "Vercel Connect adds managed Stripe API keys"
source: "Vercel News"
category: "行业资讯"
score: 66
published: "2026-10-24T01:00:00+08:00"
link: "https://vercel.com/changelog/vercel-connect-adds-managed-stripe-api-keys"
tags: ["Stripe密钥", "Agent权限", "Vercel"]
---

# Vercel Connect adds managed Stripe API keys

Vercel Connect 可为每个 Agent 或任务生成权限受限的独立 Stripe API Key。

[阅读原文](https://vercel.com/changelog/vercel-connect-adds-managed-stripe-api-keys)

## 内容

[Vercel Connect](https://vercel.com/docs/connect) can now create a separate [restricted Stripe API key](https://docs.stripe.com/keys/restricted-api-keys) for each agent or task. When you create a Stripe connector, you can now choose Managed API Key as the connection method.

Vercel creates the key in your Stripe account, limited to the permissions you pick. The existing MCP and bring-your-own API key methods are unchanged.

type: embedded-entry-inline id: 3rOuKp0F4Nk80dMYJ5QX6U

Most apps and agents run on Stripe’s default secret key, which has full access to the account. With per-agent keys, each agent gets only the access its job needs. For example, a daily revenue report agent can be limited to read-only access to charges, and an onboarding agent can be limited to write access to customers.

Vercel creates and stores the key, so there is no secret key to paste. You can rotate it from the connector's settings without redeploying, and the old key stays valid for up to 24 hours while you switch.

### Add the Stripe connector

Create a Stripe connector from the connectors directory, choose Managed API Key, pick its permissions, and attach it to your project. You can also start from the CLI, which opens the browser to finish setup:

type: embedded-entry-inline id: 1I7ChkvBWny4SCOzp2xI3E

type: embedded-entry-inline id: 66OV4WkA85AVl8hbRgk4PU

To get started, add the [Stripe connector](https://vercel.com/connect/stripe) or read the [documentation](https://vercel.com/docs/connect/quickstart).

[Read more](https://vercel.com/changelog/vercel-connect-adds-managed-stripe-api-keys)
