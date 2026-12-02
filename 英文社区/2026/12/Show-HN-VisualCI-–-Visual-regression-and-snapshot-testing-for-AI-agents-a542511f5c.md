---
title: "Show HN: VisualCI – Visual regression and snapshot testing for AI agents"
source: "Hacker News · AI（hnrss 第三方聚合）"
category: "英文社区"
score: 66
published: "2026-12-02T14:59:19+08:00"
link: "https://news.ycombinator.com/item?id=50726040"
tags: ["VisualCI", "视觉回归测试", "AI Agent"]
---

# Show HN: VisualCI – Visual regression and snapshot testing for AI agents

开发者开源VisualCI，为AI Agent提供视觉回归与快照测试，支持MCP与PDF比对。

[阅读原文](https://news.ycombinator.com/item?id=50726040)

## 内容

Hi HN, I built a visual regression testing service called VisualCI. I'm the founder of DocSpring (a PDF generation service). We used to have all our PDF page images checked in to our repo, so I built this service to compare rendered page differences in a browser. We also use it for browser screenshots and snapshot tests (JSON, text, React components, etc.)

This is a fairly crowded market, but here's what makes VisualCI different:

- It's open source (Apache-2.0) and you can self-host it

- The hosted service is free for open source projects (up to 1M credits per month.)

- It's built for the AI agents who write the code and fix CI. Agents can do everything via the MCP server and CLI.

- It's one of the only regression testing services that supports PDFs. VisualCI renders each page of the PDF as image and text, and shows you the diffs for approval. It can detect if a page was removed or if text moved onto a different page.

- It supports snapshot tests (Jest, Vitest, insta, etc.) Instead of committing snapshots to your repo and failing CI when something changes, you can send them to VisualCI instead. CI stays green, and the GitHub check stays 'in progress' until your agent approves or rejects the change. So an approved change doesn't fail the build and you can deploy straight away.

- It supports browser and mobile screenshots too. You can even choose to publish some of those screenshots under stable URLs. Those images can then be used in your homepage or docs, so they're automatically updated whenever a new screenshot is approved and a PR is merged.

- It's cheaper than many alternatives. We have a generous free tier and our Team plan is $29/mo for 1M credits per month. You can set up auto-topup and buy 500k credit packs for $15.

Please let me know if you have any feature requests - I can probably add support for anything you need very quickly.

---

Comments URL: <https://news.ycombinator.com/item?id=50726040>

Points: 2

# Comments: 2
