---
title: "Vercel Drives adds CLI commands and standalone SDKs"
source: "Vercel News"
category: "行业资讯"
score: 65
published: "2026-11-23T13:00:00+08:00"
link: "https://vercel.com/changelog/vercel-drives-adds-cli-commands-and-standalone-sdks"
tags: ["Vercel Drives", "CLI", "SDK"]
---

# Vercel Drives adds CLI commands and standalone SDKs

Vercel Drives 新增 CLI 命令与 TypeScript、Python 独立 SDK，并提供 REST API 和独立权限。

[阅读原文](https://vercel.com/changelog/vercel-drives-adds-cli-commands-and-standalone-sdks)

## 内容

You can now create, list, fork, and delete [Vercel Drives](https://vercel.com/docs/drives) with the new `vercel drives` commands or standalone SDKs for TypeScript (`@vercel/drives`) and Python (`vercel-drives`). Drives also have a [REST API](https://vercel.com/docs/rest-api/drives/list-drives) at `/v1/drives` and Drive-specific permissions, so managing them no longer requires Sandbox APIs or permissions.

With the latest Vercel CLI, link your project with `vercel link` if needed, then run:

Install the TypeScript SDK with `npm install @vercel/drives`, or the Python SDK with `pip install vercel-drives`, then run:

Drives still mount into Vercel Sandboxes as before, and existing Sandbox CLI commands and SDK code continue to work. Drives also now have their own pages in the [Vercel dashboard](https://vercel.com/d?to=%2F%5Bteam%5D%2F%5Bproject%5D%2Fdrives&title=Drives) and [Observability](https://vercel.com/d?to=/%5Bteam%5D/~/observability/drives).

Drives are available on Hobby, Pro, and Enterprise plans. Learn more in the [Drives documentation](https://vercel.com/docs/drives).

[Read more](https://vercel.com/changelog/vercel-drives-adds-cli-commands-and-standalone-sdks)
