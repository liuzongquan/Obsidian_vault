---
title: "Bots - Precursor adds Monitor mode"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 66
published: "2026-10-19T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-10-19-precursor-monitor-mode/"
tags: ["Cloudflare", "Precursor", "Monitor模式"]
---

# Bots - Precursor adds Monitor mode

Cloudflare 为 Precursor 机器人检测新增 Monitor 模式，可在不影响 bot 评分下测试。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-10-19-precursor-monitor-mode/)

## 内容

We released Monitor mode at customers' request so they can test Precursor and the Precursor Interstitial without updating bot score.

In **Security** > **Settings**, the Precursor **Status** dropdown now offers *Off*, *Monitor*, and *Arm*. Selecting *Arm* means Precursor detections can affect bot score and Challenge clearance. Selecting *Monitor* means Precursor detections do not affect bot score or Challenge clearance.

![Precursor Status dropdown with Off, Monitor, and Arm options](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=739,height=235,format=webp/_astro/precursor-monitor-mode-status.CRb5Sudr.png)

We also separated the Precursor Interstitial from the mode. Set the sitewide default with **Show Interstitial**, then add **Interstitial Rules** to customize it for specific requests. For example, leave **Show Interstitial** off across most of your site, but require an interstitial Challenge on `/checkout` to enforce a valid session before purchase.

![Precursor settings with Show Interstitial off and an Open interstitial rules button](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=600,height=441,format=webp/_astro/precursor-interstitial-settings.Bpb_aV0o.png)

For more information, refer to the [**Precursor**](https://developers.cloudflare.com/cloudflare-challenges/precursor/) documentation.
