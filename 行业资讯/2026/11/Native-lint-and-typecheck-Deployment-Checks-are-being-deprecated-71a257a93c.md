---
title: "Native lint and typecheck Deployment Checks are being deprecated"
source: "Vercel News"
category: "行业资讯"
score: 60
published: "2026-11-17T21:00:00+08:00"
link: "https://vercel.com/changelog/native-lint-and-typecheck-deployment-checks-are-being-deprecated"
tags: ["Vercel CI", "lint检查", "弃用"]
---

# Native lint and typecheck Deployment Checks are being deprecated

Vercel宣布原生lint与typecheck部署检查将弃用，2026年11月30日移除，需迁移至Vercel CI。

[阅读原文](https://vercel.com/changelog/native-lint-and-typecheck-deployment-checks-are-being-deprecated)

## 内容

Native lint and typecheck [Deployment Checks](https://vercel.com/docs/deployment-checks) are being deprecated. Use [Vercel CI](https://vercel.com/docs/ci) or your own CI workflow to keep running these tasks.

## What this means

These checks run your repository’s lint and typecheck tasks on Vercel in parallel with deployment builds. New checks can no longer be added. Existing checks continue running until November 30, 2026, when they’re removed.

Other Deployment Checks and commands already running in GitHub Actions or your Build Command are unaffected.

## How to migrate

Affected checks appear as **Lint** or **Typecheck** entries with **Vercel** as the provider in your project’s [Build and Deployment settings](https://vercel.com/d?to=%2F%5Bteam%5D%2F%5Bproject%5D%2Fsettings%2Fbuild-and-deployment%23deployment-checks&title=Build+and+Deployment+Settings). Move their commands before removal. For checks that block production releases, verify how the new workflow handles failures.

You can also run these commands in your Build Command, though that may increase build time and an error will fail the deployment build.

This prompt can help your coding agent migrate lint and typecheck tasks to Vercel CI:

Read the [Vercel CI documentation](https://vercel.com/docs/ci) to learn more.

[Read more](https://vercel.com/changelog/native-lint-and-typecheck-deployment-checks-are-being-deprecated)
