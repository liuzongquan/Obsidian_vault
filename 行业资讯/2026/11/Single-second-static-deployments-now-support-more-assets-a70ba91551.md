---
title: "Single-second static deployments now support more assets"
source: "Vercel News"
category: "行业资讯"
score: 64
published: "2026-11-18T08:00:00+08:00"
link: "https://vercel.com/changelog/single-second-static-deployments-now-support-more-assets"
tags: ["静态部署", "秒级部署", "Vercel"]
---

# Single-second static deployments now support more assets

Vercel秒级静态部署新增对CSS、图片、字体等资源的支持，单次最多100个文件、25MB。

[阅读原文](https://vercel.com/changelog/single-second-static-deployments-now-support-more-assets)

## 内容

[Instant deployments](https://vercel.com/changelog/sub-second-artifact-deployments-are-now-supported-in-vercel-cli) let you deploy eligible static sites to Vercel in about a second, without a build step. They now support CSS, images, fonts, and other assets alongside HTML and Markdown.

Deploy a landing page with its stylesheet and images, or a report created by your coding agent, through the [Vercel CLI](https://vercel.com/docs/cli/deploy) or [REST API](https://vercel.com/docs/rest-api/deployments/create-a-new-deployment). With the CLI, run:

Newly supported file types include:

* **Styles and data:** CSS, JSON, XML, plain text, and web manifests
* **Images:** SVG, PNG, JPEG, GIF, WebP, AVIF, and ICO
* **Fonts:** WOFF, WOFF2, TTF, OTF, and EOT
* **Documents and media:** PDF, MP4, WebM, MP3, WAV, and OGG

Instant deployments support up to 100 files totaling 25 MB or less. Vercel detects eligible deployments automatically, with no configuration required.

Deployments that exceed these limits, include JavaScript or other unsupported files, or are triggered by Git still build as before. The same applies to projects with a framework preset, custom build settings, a root-level `package.json` or Vercel configuration file such as `vercel.json`, or a `public/` directory.

This update is rolling out across all plans. Learn more in the [deployment documentation](https://vercel.com/docs/cli/deploy#fast-static-deployments).

[Read more](https://vercel.com/changelog/single-second-static-deployments-now-support-more-assets)
