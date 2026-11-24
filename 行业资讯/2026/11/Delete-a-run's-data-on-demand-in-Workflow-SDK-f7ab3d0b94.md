---
title: "Delete a run's data on demand in Workflow SDK"
source: "Vercel News"
category: "行业资讯"
score: 70
published: "2026-11-24T13:00:00+08:00"
link: "https://vercel.com/changelog/delete-run-data-workflow-sdk"
tags: ["Workflow SDK", "数据删除"]
---

# Delete a run's data on demand in Workflow SDK

Vercel Workflow SDK 5.7.0支持按需删除已完成运行的数据，满足合规与敏感数据清除需求。

[阅读原文](https://vercel.com/changelog/delete-run-data-workflow-sdk)

## 内容

The [Workflow SDK](https://workflow-sdk.dev) now lets you delete a finished run's stored data on demand. This feature gives you the ability to quickly meet compliance and security requirements when sensitive data needs to be purged from run payloads.

Deleting a run's data deletes any inputs, outputs, hook payloads, and error traces for the run and its related entities. This does **not** delete the run's [metadata](https://workflow-sdk.dev/docs/observability/retention): the run is still listed in observability. Attributes, hook tokens, and timings for steps and events can still be inspected.

You can delete a run's data from the Vercel Dashboard, or via the CLI:

You can also delete a run's data programmatically from your code:

Deletion applies to finished runs only, so a run that is still going is skipped and keeps running. If you want to delete a run's payload as soon as it finishes, use the [retention settings](https://workflow-sdk.dev/docs/observability/retention) instead.

Upgrade to `workflow@5.7.0` or higher to use this feature. Learn more in the [`deleteRuns()` reference](https://workflow-sdk.dev/docs/api-reference/workflow-api/delete-runs).

[Read more](https://vercel.com/changelog/delete-run-data-workflow-sdk)
