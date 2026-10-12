---
title: "API Shield - Run schema learning on demand"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 62
published: "2026-10-12T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-10-12-manual-schema-learning/"
tags: ["API Shield", "Schema学习", "Cloudflare"]
---

# API Shield - Run schema learning on demand

Cloudflare API Shield支持按需手动运行Schema学习，无需等待每周计划。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-10-12-manual-schema-learning/)

## 内容

You can now manually request an API Shield schema learning run without waiting for the weekly schedule. Use this during testing after sending representative traffic to your API.

In **Web Assets** > **Operations**, open the **More options** menu for the operations table and select **Ad-hoc learn schema**. In the **Schema learning** dialog, select **Run learning**. The run covers the entire zone and uses observed traffic. Existing learning thresholds still apply.

The dialog shows the learning status and last completed run for the zone. The **Learned schema** view shows the learning result and last learning run for each operation. You can review individual results while the zone-wide run continues.

For instructions and traffic requirements, refer to [Run schema learning manually](https://developers.cloudflare.com/api-shield/management-and-monitoring/endpoint-management/schema-learning/#run-schema-learning-manually).
