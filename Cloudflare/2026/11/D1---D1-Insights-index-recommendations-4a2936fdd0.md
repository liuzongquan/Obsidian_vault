---
title: "D1 - D1 Insights index recommendations"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 65
published: "2026-11-25T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-11-25-d1-index-recommendations/"
tags: ["D1 Insights", "索引推荐", "数据库"]
---

# D1 - D1 Insights index recommendations

Cloudflare D1 Insights新增索引推荐，给出CREATE INDEX语句及相关查询指标。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-11-25-d1-index-recommendations/)

## 内容

D1 Insights now recommends indexes for your D1 databases. Each recommendation includes a `CREATE INDEX` statement, the queries it is expected to speed up, and usage metrics for those queries.

You can turn recommendations on or off in the dashboard, with the Cloudflare CLI, or with the API.

Review recommendations on the **Metrics** tab of a database in the dashboard, or list them with the Cloudflare CLI:

```
npx cf@latest d1 insights recommendations
```

For more information, refer to [Index recommendations](https://developers.cloudflare.com/d1/observability/metrics-analytics/index-recommendations/).
