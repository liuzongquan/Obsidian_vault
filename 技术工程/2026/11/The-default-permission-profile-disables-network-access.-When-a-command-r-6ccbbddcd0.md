---
title: "The default permission profile disables network access. When a command requests access, Codex may pr..."
source: "OpenAI Developers(@OpenAIDevs)"
category: "技术工程"
score: 74
published: "2026-11-19T03:01:27+08:00"
link: "https://x.com/OpenAIDevs/status/2123129477047718171"
tags: ["Codex", "网络代理", "域白名单"]
---

# The default permission profile disables network access. When a command requests access, Codex may pr...

OpenAI说明Codex沙箱默认断网，网络代理按权限配置的域名规则决定是否放行请求。

[阅读原文](https://x.com/OpenAIDevs/status/2123129477047718171)

## 内容

The default permission profile disables network access. When a command requests access, Codex may prompt the user directly or route the request to auto-review.  
  
If your build regularly downloads from a package registry, you can allow the registry’s domain in a permission profile with the network proxy enabled. The proxy checks each request against the profile’s domain rules to decide whether to forward it. Matching requests don’t need separate network approval each time.  
  
The network proxy’s core request-handling and policy logic is shared across all three major operating systems. Proxy setup and sandbox integration are OS-specific.  
  
On Linux, the command connects to a listener inside its isolated namespace. A process outside the sandbox relays those connections to the configured proxy.

![Tweet Image](https://pbs.twimg.com/media/HXbeunMXMAAyYoZ.png)

💬2🔄2❤️11👀3277📊3
