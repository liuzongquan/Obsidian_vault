---
title: "this is great deepdive into what a managed harness looks like! some quick thoughts while reading:\n\n-..."
source: "Harrison Chase(@hwchase17)"
category: "综合"
score: 82
published: "2026-10-21T05:01:58+08:00"
link: "https://x.com/hwchase17/status/2112650555852275951"
tags: ["LangChain", "Agent harness", "deepagents"]
---

# this is great deepdive into what a managed harness looks like! some quick thoughts while reading:

-...

Harrison Chase点评Ramp自建agent harness的实践，强调模型无关、自建可观测性与sandbox-as-a-tool趋势。

[阅读原文](https://x.com/hwchase17/status/2112650555852275951)

## 内容

this is great deepdive into what a managed harness looks like! some quick thoughts while reading:  
  
- many diff types of agents built on it. doesnt surprise me - a lot of agents look very similar inside these days  
  
- why not use off the shelf? (1) model and provider agnostic), (2) co-build with product teams, (3) own observability stack. I very much agree with points 1 and 3!!! and is something we obviously emphasize at langchain  
  
- "The simplest agent harnesses are truly just a while loop, but when you want to support a wide array of agentic products in production, the responsibility of the harness or framework expands quite a bit" - +100 to this, is why were investing in deepagents so much  
  
- "Using the “sandbox-as-a-tool” paradigm" - the massive trend seems to be going this way (is how deepagents is architected)  
  
- "Supporting non-blocking async agents as the default". we are working on this right now for deepagents! agree is the future  
  
- "The Connectors Service is the standard interface through which agents at Ramp interact with data sources. It centralizes authentication, credential management, access controls, and tool execution behind one API. This allows us to build and maintain integrations once, and reuse them across products." Also very important! and something we're thinking a bunch about for managed deepagents

![Kiryl](https://pbs.twimg.com/profile_images/1205598529495928834/S68iY1Ux_normal.jpg)

Kiryl@kir\_lev

We at Ramp tried a bunch of agent harnesses and ended up building our own. Cloud-native, model-agnostic, tailored to our infrastructure and product.  
  
And we published how we built it: [builders.ramp.com/post/building-…](https://builders.ramp.com/post/building-laminar)

[🔗 View Quoted Tweet](https://x.com/kir_lev/status/2112632058837344749)

💬9🔄3❤️28👀2846📊13
