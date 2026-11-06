---
title: "There are so many Linux zero-day vulnerabilities these days, but on Replit we’re able to avoid 96% o..."
source: "Amjad Masad(@amasad)"
category: "综合"
score: 74
published: "2026-11-06T08:38:27+08:00"
link: "https://x.com/amasad/status/2118503241390665776"
tags: ["Replit", "microVM", "沙箱安全"]
---

# There are so many Linux zero-day vulnerabilities these days, but on Replit we’re able to avoid 96% o...

Replit CEO 称自定义内核构建可避开96%的 Linux 零日漏洞，并介绍基于 microVM 的新沙箱设计。

[阅读原文](https://x.com/amasad/status/2118503241390665776)

## 内容

There are so many Linux zero-day vulnerabilities these days, but on Replit we’re able to avoid 96% of them with our custom Kernel build.  
  
Read about our new sandbox design.

![Tweet Image](https://pbs.twimg.com/media/HWZvduIWQAAS0k6.jpg)

![Replit ⠕](https://pbs.twimg.com/profile_images/2117359211873226752/qh9X21Gw_normal.jpg)

Replit ⠕@Replit

AI agents need room to work and boundaries on what they can reach.  
  
We rebuilt Replit’s sandbox engine around microVMs, giving each sandbox its own Linux kernel.  
  
We break down the decisions behind that architecture: a minimal guest kernel, network controls enforced outside the guest, and credential brokers that let workloads make authorized requests without receiving reusable account credentials.  
  
[frontier.replit.com/sandbox-engine…](https://frontier.replit.com/sandbox-engine-microvms-part-1?utm_source=x&utm_medium=social&utm_campaign=sandbox-engine-microvms-part-1)

[🔗 View Quoted Tweet](https://x.com/Replit/status/2118388063252676938)

💬25🔄7❤️90👀13922📊26
