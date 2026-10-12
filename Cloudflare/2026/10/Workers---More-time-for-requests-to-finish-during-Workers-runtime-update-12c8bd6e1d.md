---
title: "Workers - More time for requests to finish during Workers runtime updates"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 60
published: "2026-10-12T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-10-12-longer-runtime-update-grace-period/"
tags: ["Workers", "运行时更新", "宽限期"]
---

# Workers - More time for requests to finish during Workers runtime updates

Cloudflare Workers运行时更新期间请求宽限期由30秒延长至最多20分钟。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-10-12-longer-runtime-update-grace-period/)

## 内容

Pending requests and connections to Workers now have a grace period of up to 20 minutes during Workers runtime updates. Previously, the grace period was up to 30 seconds.

This gives long-running HTTP requests, streamed AI responses, and live WebSocket sessions more time to continue before an update interrupts them.

![Runtime update timeline: up to 20 minutes, with less time for later requests and open WebSockets disconnected at the end](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=820,height=385,format=svg/_astro/runtime-update-grace-period.BVNdDnpe.svg)

Requests affected by an update already underway may have less than 20 minutes remaining. New requests do not extend the grace period. When it ends, any unfinished requests and open connections are terminated.

You should design your application to reconnect WebSockets, safely retry interrupted requests, and recover saved state after a restart. WebSockets can disconnect before the grace period ends, including connections using the [WebSocket Hibernation API](https://developers.cloudflare.com/durable-objects/best-practices/websockets/).

For more information, refer to [Workers runtime updates](https://developers.cloudflare.com/workers/platform/limits/#runtime-updates).
