---
title: "Cloudflare Images - Automatic AVIF conversion with Polish"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 70
published: "2026-11-24T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-11-24-avif-in-polish/"
tags: ["Cloudflare Polish", "AVIF", "图片压缩"]
---

# Cloudflare Images - Automatic AVIF conversion with Polish

Cloudflare Images的Polish新增自动将JPEG/PNG转换为AVIF，并说明格式选择与回退策略。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-11-24-avif-in-polish/)

## 内容

[Polish](https://developers.cloudflare.com/images/polish/) can now create AVIF versions of JPEG and PNG images served from your origin, alongside its existing WebP conversion. AVIF often produces smaller files than WebP, reducing transfer sizes and improving load times for image-heavy sites such as product catalogs, photo galleries, and news publications.

Polish automatically optimizes images on your zone that are served from your origin server. It strips metadata, applies compression, and can convert JPEG and PNG files to more efficient image formats.

[Configure Polish](https://developers.cloudflare.com/images/polish/configure-polish/) with AVIF through the [Cloudflare CLI](https://developers.cloudflare.com/images/polish/configure-polish/#cloudflare-cli), [dashboard](https://developers.cloudflare.com/images/polish/configure-polish/#dashboard), or [REST API](https://developers.cloudflare.com/images/polish/configure-polish/#rest-api):

```
cf zones settings edit polish --zone example.com --body '{"value":"lossy"}'
cf zones settings edit avif --zone example.com --body '{"value":"on"}'
cf zones settings edit webp --zone example.com --body '{"value":"on"}'
```

AVIF and WebP can be enabled at the same time. When both formats are enabled, Polish selects an output based on browser support, file size, and image quality:

* The browser must advertise AVIF support in its `Accept` header.
* Polish serves AVIF only if the converted image is smaller than the original.
* If the browser supports both AVIF and WebP, then Polish prefers AVIF.
* Browsers without AVIF support continue to receive WebP or the optimized original format.

Refer to [Configure Polish](https://developers.cloudflare.com/images/polish/configure-polish/#avif-and-webp) and [AVIF may be skipped](https://developers.cloudflare.com/images/polish/no-avif/) for format selection and fallback behavior.
