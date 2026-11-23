---
title: "Workers, Durable Objects - CPU and heap profiling for Worker Previews"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 68
published: "2026-11-23T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-11-23-previews-profiling/"
tags: ["Cloudflare Workers", "CPU分析", "性能优化"]
---

# Workers, Durable Objects - CPU and heap profiling for Worker Previews

Cloudflare 为 Worker Previews 提供 CPU 与堆内存分析，可在合并前查看分支的性能开销。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-11-23-previews-profiling/)

## 内容

You can now profile [Worker Previews](https://developers.cloudflare.com/workers/previews/), following the launch of [on-demand CPU and memory profiling ↗︎](https://blog.cloudflare.com/workers-on-demand-profiling/) for Workers and Durable Objects. This lets you see what a pull request costs in CPU and memory before you merge it.

Send traffic to a Preview, capture a CPU or heap profile from one of its deployments, and see which functions in your branch use the most CPU time or memory. Push a fix, profile the next deployment, and compare. Production stays untouched the whole time.

![Flamegraph of a Preview CPU profile showing scoreProduct, tokenize, formatPrice, and buildProduct under handleSearch](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=1929,height=904,format=webp/_astro/profile-flamegraph.CljVEwJ4.png)

In this Preview, `formatPrice` takes almost a third of the CPU time because it creates a new `Intl.NumberFormat` for every product. A slowdown like this is easy to miss in code review, but it stands out in a flamegraph.

#### Let your agent optimize performance

Previews give coding agents a safe place to iterate on performance. An agent can deploy a Preview, send it load, capture a profile, rewrite the hottest function, and deploy again, until CPU time stops dropping. Each Preview deployment has its own ID, so every profile maps to an exact version of the code.

![](https://developers.cloudflare.com/icons/agents/claude/light.svg)![](https://developers.cloudflare.com/icons/agents/claude/dark.svg)![](https://developers.cloudflare.com/icons/agents/codex/light.svg)![](https://developers.cloudflare.com/icons/agents/codex/dark.svg)![](https://developers.cloudflare.com/icons/agents/cursor/light.svg)![](https://developers.cloudflare.com/icons/agents/cursor/dark.svg)![](https://developers.cloudflare.com/icons/agents/opencode/light.svg)![](https://developers.cloudflare.com/icons/agents/opencode/dark.svg)Copy promptPrompt copied!

Capture a profile with the [Cloudflare CLI](https://developers.cloudflare.com/cf/):

```
cf previews deployments profile latest \
  --worker my-worker \
  --preview my-preview \
  --duration-ms 5000 \
  --profile-type cpu > preview-cpu.pprof
```

Or with the API. Use `latest` to target the newest deployment of the Preview:

```
curl --request POST \
  "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/workers/$WORKER_ID/previews/$PREVIEW_ID/deployments/latest/profile" \
  --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
  --header "Content-Type: application/json" \
  --data '{"duration_ms": 5000, "profile_type": "cpu"}' \
  --output preview-cpu.pprof.gz
```

#### Profile in the dashboard

Open your Preview, select **Observability**, and switch the view to *Flamegraph*. Choose a profile type and a Preview deployment, then select **Capture profile**. Explore the result as a flamegraph or table, or download the raw pprof file.

#### Profile Durable Objects on a Preview

Every Preview gets its own [Durable Object namespaces](https://developers.cloudflare.com/workers/previews/resources/#durable-objects). To see what one object is doing on your branch, profile it by ID, just like in production.

To get started, refer to [Profile a Preview](https://developers.cloudflare.com/workers/previews/test-and-debug/#profile-a-preview).
