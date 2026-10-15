---
title: "Cloudflare One, Workers, Gateway - Gateway and Workers integration is now in public beta"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 65
published: "2026-10-15T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-10-15-gateway-workers-public-beta/"
tags: ["Cloudflare Gateway", "Workers", "Zero Trust"]
---

# Cloudflare One, Workers, Gateway - Gateway and Workers integration is now in public beta

Cloudflare Gateway 与 Workers 集成进入公测，Forward 动作可对放行流量运行自有代码并改写请求响应。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-10-15-gateway-workers-public-beta/)

## 内容

Cloudflare Gateway now integrates with Cloudflare Workers in public beta on all Zero Trust plans. You can use the **Forward** action in [Gateway HTTP policies](https://developers.cloudflare.com/cloudflare-one/traffic-controls/http-policies/) to run your own code on matching, permitted traffic without managing a separate proxy.

The **Forward** action lets you transform HTTP requests and responses, return a coaching page, or run background tasks such as Slack notifications and R2 captures. Your Worker receives the request and [Gateway context](https://developers.cloudflare.com/cloudflare-one/traffic-controls/integrate-workers/available-context/), including connection metadata, user identity, and device posture when available.

![A matching Gateway Forward policy sends HTTP traffic to a Worker, which processes requests and responses for Internet or private-network upstream services.](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=2048,height=1053,format=webp/_astro/gateway-workers-forward.CFUFJAE0.png)

Gateway handles the proxy connection, TLS decryption, and upstream routing. It evaluates HTTP request policies before Forward policies and inspects the final response before returning it to the user.

Gateway inspects the original request body before delivering it to your Worker. A body-inspection Block decision can interrupt the Worker.

To get started, [deploy a Worker and configure a Forward policy](https://developers.cloudflare.com/cloudflare-one/traffic-controls/integrate-workers/forward-traffic/), or adapt one of the [Worker templates](https://developers.cloudflare.com/cloudflare-one/traffic-controls/integrate-workers/worker-templates/).
