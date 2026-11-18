---
title: "Speed Insights now measures soft navigations"
source: "Vercel News"
category: "行业资讯"
score: 68
published: "2026-11-17T20:40:00+08:00"
link: "https://vercel.com/changelog/speed-insights-now-measures-soft-navigations"
tags: ["Speed Insights", "软导航", "Web性能"]
---

# Speed Insights now measures soft navigations

Vercel Speed Insights新增软导航（客户端路由切换）性能测量，默认开启，支持LCP、FCP、INP、CLS。

[阅读原文](https://vercel.com/changelog/speed-insights-now-measures-soft-navigations)

## 内容

[Speed Insights](https://vercel.com/docs/speed-insights) now measures soft navigations: client-side route changes that update page content without a full reload. This means you can now track performance as users move through your app, not just on full-page loads.

Speed Insights captures LCP, FCP, INP, and CLS for soft navigations and includes these measurements in your Real Experience Score. TTFB is not captured because there is no new document request.

Soft-navigation tracking is enabled by default for all projects using Speed Insights, with no action required. It works with modern web frameworks such as Next.js, SvelteKit, and Nuxt, in Chromium-based browsers.

In your project's [Speed Insights dashboard](https://vercel.com/d?to=%2F%5Bteam%5D%2F%5Bproject%5D%2Fspeed-insights&title=Speed+Insights), use the new **Navigation Type** filter to view **All**, **Hard**, or **Soft** navigation data.

Soft-navigation events count toward Speed Insights Plus usage. Existing Plus customers will receive an email with details about when billing for these events begins. For projects that newly enable Plus, these events are billed from the start.

To disable soft-navigation tracking, set [`softNavs`](https://vercel.com/docs/speed-insights/package#softnavs) to `false` in your application code and redeploy. This option requires `@vercel/speed-insights` version 2.1.0 or later:

Learn more in the [Speed Insights documentation](https://vercel.com/docs/speed-insights/metrics#understanding-data-points).

[Read more](https://vercel.com/changelog/speed-insights-now-measures-soft-navigations)
