---
title: "Workers, Cloudflare CLI - Test Cron Triggers with Local Explorer"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 66
published: "2026-10-17T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-10-17-local-explorer-cron-triggers/"
tags: ["Cron Triggers", "Local Explorer", "wrangler dev"]
---

# Workers, Cloudflare CLI - Test Cron Triggers with Local Explorer

Cloudflare Local Explorer支持本地开发时手动触发Worker的Cron定时任务并查看执行结果。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-10-17-local-explorer-cron-triggers/)

## 内容

Local Explorer can now send one-off Cron Trigger invocations to a Worker's `scheduled()` handler during local development. This removes the need to construct request URLs when testing handler behavior.

Start your local development server with [`cf dev`](https://developers.cloudflare.com/cf/projects/#start-development), [`wrangler dev`](https://developers.cloudflare.com/workers/wrangler/commands/general/#dev), or the [Cloudflare Vite plugin](https://developers.cloudflare.com/workers/vite-plugin/). Open `/cdn-cgi/local/explorer` on the server URL and select **Cron Triggers**.

The browser interface supports the following tasks:

* Invoke configured cron expressions
* Build ad hoc expressions
* Set reusable scheduled times
* Inspect outcomes and `noRetry()` status

Ad hoc triggers and scheduled time presets stay in your browser. They do not change `cloudflare.config.ts`, your Wrangler configuration, or deployed Cron Triggers. Local development does not run cron schedules automatically.

Full logs and traces are available in the development session that owns the Worker when that session has **Observability** turned on.

The following example uses port `8787`. Replace it with your development server port, such as `5173` for Vite.

The Local Explorer API exposes the same operation for tools and AI agents. The request targets an exact Worker name and accepts a cron expression and optional scheduled time:

```
curl -X POST \
  "http://localhost:8787/cdn-cgi/local/explorer/api/local/scheduled?worker=my-worker" \
  -H "Content-Type: application/json" \
  --data '{"cron":"0 * * * *","scheduled_time":1745856238000}'
```

For more details, refer to [Test Cron Triggers with Local Explorer](https://developers.cloudflare.com/workers/local-development/local-explorer/#test-cron-triggers).
