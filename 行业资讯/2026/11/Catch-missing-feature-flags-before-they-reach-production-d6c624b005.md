---
title: "Catch missing feature flags before they reach production"
source: "Vercel News"
category: "行业资讯"
score: 72
published: "2026-11-23T17:14:00+08:00"
link: "https://vercel.com/changelog/catch-missing-feature-flags-before-they-reach-production"
tags: ["Vercel Flags", "部署检查", "Feature Flag"]
---

# Catch missing feature flags before they reach production

Vercel Flags新增部署检查，代码中声明但未创建的flag将阻断上线。

[阅读原文](https://vercel.com/changelog/catch-missing-feature-flags-before-they-reach-production)

## 内容

[Vercel Flags](https://vercel.com/docs/flags/vercel-flags) can now block a deployment from reaching production if you’ve declared a flag in code but haven’t created it in your project. Without that definition, your app can silently fall back to the flag’s default value, even if that turns on a feature you meant to keep off.

The **Flag Definitions Present** [Deployment Check](https://vercel.com/docs/deployment-checks#native-deployment-checks) runs when a deployment is ready. If any flags are missing, the check fails and lists them in the results, where you can create each one before redeploying.

The check reads your [Flags SDK](https://vercel.com/docs/flags/flags-sdk-reference) discovery endpoint and requires `FLAGS_SECRET` to be set in your project’s environment.

To turn on blocking, teams on all plans can enable the check in their project’s [Build and Deployment settings](https://vercel.com/d?to=%2F%5Bteam%5D%2F%5Bproject%5D%2Fsettings%2Fbuild-and-deployment%23deployment-checks) and mark it as required. See the [Deployment Checks documentation](https://vercel.com/docs/deployment-checks#flag-definitions-present) for setup details.

[Read more](https://vercel.com/changelog/catch-missing-feature-flags-before-they-reach-production)
