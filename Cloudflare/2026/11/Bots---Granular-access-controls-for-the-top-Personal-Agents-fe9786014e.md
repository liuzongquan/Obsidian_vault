---
title: "Bots - Granular access controls for the top Personal Agents"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 70
published: "2026-11-04T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-11-04-personal-agent-policies/"
tags: ["Cloudflare", "Personal Agents", "访问控制"]
---

# Bots - Granular access controls for the top Personal Agents

Cloudflare将AI机器人策略更名为AI爬虫与Agent访问策略，可对主流个人Agent逐个设置权限。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-11-04-personal-agent-policies/)

## 内容

The **Configure AI bot policies** setting is now named **AI Crawler and Agent access policies**.

Personal agents act on a person's behalf, fetching information or browsing in response to a request. The updated policies let you set actions for the top Personal Agents individually. This gives you control over agent access while allowing visitors to use agents to find answers or compare products using your site's content.

Customize how Personal Agents access your site via **Security** > **Settings** > **AI Crawler and Agent access policies**.

![AI Crawler and Agent access policies dialog showing the Agents policy and individual Personal Agents settings](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=950,height=841,format=webp/_astro/personal-agent-policies.CPPzzzej.png)

**Personal Agents** inherit your existing **Agents** policy by default. Cloudflare recommends *Allow (do not block)* for Personal Agents.

For more information, check out our [blog ↗︎](https://blog.cloudflare.com/personal-agents-visibility-control) or refer to our documentation for [AI Crawler and Agent access policies](https://developers.cloudflare.com/bots/additional-configurations/block-ai-bots/).
