---
title: "Vercel Connect adds Enterprise-Managed Authorization"
source: "Vercel News"
category: "行业资讯"
score: 68
published: "2026-10-15T08:00:00+08:00"
link: "https://vercel.com/changelog/vercel-connect-adds-enterprise-managed-authorization"
tags: ["Vercel Connect", "EMA", "Okta"]
---

# Vercel Connect adds Enterprise-Managed Authorization

Vercel Connect 推出企业管理授权 EMA 公测，管理员可通过身份提供商统一授予或撤销代理访问服务的权限。

[阅读原文](https://vercel.com/changelog/vercel-connect-adds-enterprise-managed-authorization)

## 内容

[Vercel Connect](https://vercel.com/connect) now supports [Enterprise-Managed Authorization (EMA)](https://vercel.com/docs/connect/ema) in public beta. Your apps and agents can access supported services on behalf of signed-in users without separate consent prompts for each service.

Here's how access works:

* **Admin-managed access:** Administrators can grant or revoke access to supported services through the identity provider.
* **Corporate sign-in:** Users sign into your app with their corporate account through a compatible identity provider such as [Okta](https://developer.okta.com/docs/concepts/xaa/).
* **Scoped tokens:** Your app requests the scopes it needs, and Connect handles token exchange, caching, and renewal. Access is limited to approved scopes and the user’s existing service permissions.

If your app uses [Vercel Passport](https://vercel.com/passport), you can request a token for [Slack’s Model Context Protocol (MCP) server](https://docs.slack.dev/authentication/enterprise-managed-authorization/) with the signed-in user’s identity:

type: embedded-entry-inline id: 1T9cFkjaRDDmRFQ5bWVmD6

Connect supports [Cross-App Access (XAA)](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-identity-assertion-authz-grant), including its use for MCP authorization through EMA. Follow the [Vercel Connect EMA setup guide](https://vercel.com/docs/connect/ema) to configure your identity provider and services and enable EMA on their Connect connectors.

[Read more](https://vercel.com/changelog/vercel-connect-adds-enterprise-managed-authorization)
