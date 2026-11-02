---
title: "Evaluate Vercel Flags from another project without sharing SDK keys."
source: "Vercel News"
category: "行业资讯"
score: 60
published: "2026-11-03T00:00:00+08:00"
link: "https://vercel.com/changelog/evaluate-vercel-flags-from-another-project-without-sharing-sdk-keys"
tags: ["Vercel Flags", "Project Connections", "SDK密钥"]
---

# Evaluate Vercel Flags from another project without sharing SDK keys.

Vercel推出Project Connections，跨项目读取Feature Flags无需共享SDK密钥，改用部署身份鉴权。

[阅读原文](https://vercel.com/changelog/evaluate-vercel-flags-from-another-project-without-sharing-sdk-keys)

## 内容

[Project Connections](https://vercel.com/docs/flags/vercel-flags/project-connections) let applications evaluate flags defined in another Vercel project within the same team, without managing SDK keys.

Previously, sharing flags between projects required copying a server SDK key into an environment variable and managing it manually. Connected projects authenticate using their deployment’s identity. For local development, `vercel env pull` retrieves your project’s OIDC token.

Manage access from the **Connections** page under your project's Flags section, or with `vercel flags connections` in the CLI. Connections grant read-only access across all environments. The consumer deployment determines the flag environment (production deployments evaluate production flags).

In the consumer application, create an adapter with the source project’s ID.

Access can be revoked without redeploying.

Project Connections are available on all plans and require `@flags-sdk/vercel` `1.6.0` or later, or `@vercel/flags-core` `1.11.0` or later when using the core library directly. Managing connections from the CLI requires Vercel CLI `63.0.0` or later.

Learn more in the [Vercel Flags documentation](https://vercel.com/docs/flags/vercel-flags/project-connections)

[Read more](https://vercel.com/changelog/evaluate-vercel-flags-from-another-project-without-sharing-sdk-keys)
