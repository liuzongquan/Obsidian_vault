---
title: "Vercel CLI supports OIDC token exchange"
source: "Vercel News"
category: "行业资讯"
score: 67
published: "2026-12-04T22:50:00+08:00"
link: "https://vercel.com/changelog/vercel-cli-supports-oidc-token-exchange"
tags: ["Vercel CLI", "OIDC", "WIF"]
---

# Vercel CLI supports OIDC token exchange

Vercel CLI支持用OIDC令牌换取短时访问令牌，替代长期PAT，属于非AI的CI安全更新。

[阅读原文](https://vercel.com/changelog/vercel-cli-supports-oidc-token-exchange)

## 内容

You can now exchange OIDC tokens from trusted workloads, including [GitHub workflows](https://github.com/vercel/authenticate-cli-action/), for short-lived Vercel CLI access tokens. This is known as Workload Identity Federation (WIF), and it's a more secure alternative to long-lived Personal Access Tokens (PATs).

Your team's OIDC policies control what these tokens can do, not a specific team member or their role, and each token grants only what its policy allows.

We recommend migrating CI/CD workflows from PATs to OIDC. Some CLI commands still require a user token.

Get started by adding a [Vercel CLI policy](https://vercel.com/d?to=%2F%5Bteam%5D%2F%7E%2Fsettings%2Fbuild-and-deployment%3FaddOidcPolicy%3Dvercel-cli&title=Add+a+Vercel+CLI+OIDC+Policy) under Settings → Build and Deployment → [OIDC Policies](https://vercel.com/d?to=%2F%5Bteam%5D%2F%7E%2Fsettings%2Fbuild-and-deployment%23oidc-cli-policies&title=OIDC+Policies), or with the new [`vercel oidc-policies`](https://vercel.com/docs/cli/oidc-policies) command.

Learn more in the [documentation](https://vercel.com/docs/cli/oidc).

[Read more](https://vercel.com/changelog/vercel-cli-supports-oidc-token-exchange)
