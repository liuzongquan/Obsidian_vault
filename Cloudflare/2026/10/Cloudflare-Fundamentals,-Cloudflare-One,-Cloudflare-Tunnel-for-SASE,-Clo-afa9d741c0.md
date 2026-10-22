---
title: "Cloudflare Fundamentals, Cloudflare One, Cloudflare Tunnel for SASE, Cloudflare Tunnel - Granular Tunnel Read And Monitor role is generally available"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 60
published: "2026-10-22T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-10-22-granular-read-and-monitor-ga/"
tags: ["Cloudflare Tunnel", "细粒度权限"]
---

# Cloudflare Fundamentals, Cloudflare One, Cloudflare Tunnel for SASE, Cloudflare Tunnel - Granular Tunnel Read And Monitor role is generally available

Cloudflare Tunnel细粒度只读及日志流角色正式可用，可仅授权指定隧道。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-10-22-granular-read-and-monitor-ga/)

## 内容

The **Cloudflare Tunnel - Granular Connector cloudflared Read And Monitor** role is now generally available. You can grant a member read access and log streaming for specific [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/) instances without granting write access or access to every Tunnel in your account.

This role includes the same access as **Cloudflare Tunnel - Granular Connector cloudflared Read**: viewing selected Tunnels, their IP and hostname routes, and connector host details. It also grants [remote log streaming](https://developers.cloudflare.com/tunnel/observability/#remote-log-streaming), so support operators can troubleshoot a Tunnel without changing its configuration. The existing **Read** role does not grant log streaming access.

To assign the role, follow [Grant a granular permission](https://developers.cloudflare.com/tunnel/guides/granular-permissions/#grant-a-granular-permission). For the available roles, refer to the [resource-scoped roles reference](https://developers.cloudflare.com/fundamentals/manage-members/roles/#resource-scoped-roles).
