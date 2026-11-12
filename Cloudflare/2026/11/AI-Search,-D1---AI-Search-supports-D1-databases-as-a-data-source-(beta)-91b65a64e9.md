---
title: "AI Search, D1 - AI Search supports D1 databases as a data source (beta)"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 72
published: "2026-11-12T20:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-11-12-d1-data-source/"
tags: ["Cloudflare", "AI Search", "D1数据库"]
---

# AI Search, D1 - AI Search supports D1 databases as a data source (beta)

Cloudflare AI Search支持以D1数据库为数据源，目前为beta。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-11-12-d1-data-source/)

## 内容

[AI Search](https://developers.cloudflare.com/ai-search/) can now use a [D1](https://developers.cloudflare.com/d1/) database as a data source. AI Search runs a read-only query that you provide and indexes each returned row as a separate document. Scheduled syncs keep the index current as rows are added, changed, or removed.

Create D1-backed instances from the dashboard, the REST API, or the Workers binding.

![Selecting a D1 database as the data source when creating an AI Search instance in the dashboard](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=1964,height=1676,format=webp/_astro/d1-data-source-dashboard.DkeDgrZb.png)

```
curl -X POST "https://api.cloudflare.com/client/v4/accounts/<ACCOUNT_ID>/ai-search/namespaces/default/instances" \
  -H "Authorization: Bearer <API_TOKEN>" \
  -H "Content-Type: application/json" \
  --data '{
    "id": "help-center",
    "type": "d1",
    "source": "<D1_DATABASE_ID>",
    "token_id": "<SERVICE_TOKEN_ID>",
    "source_params": {
      "d1": {
        "query": "SELECT article_id AS id, title, content, category AS meta_category\nFROM articles\nWHERE published = 1"
      }
    }
  }'
```

Learn more in [D1 data source](https://developers.cloudflare.com/ai-search/configuration/data-source/d1/).
