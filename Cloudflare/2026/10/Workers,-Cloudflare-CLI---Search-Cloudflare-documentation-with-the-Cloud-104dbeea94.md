---
title: "Workers, Cloudflare CLI - Search Cloudflare documentation with the Cloudflare CLI"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 65
published: "2026-10-16T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-10-16-docs-search/"
tags: ["cf docs", "CLI", "文档搜索"]
---

# Workers, Cloudflare CLI - Search Cloudflare documentation with the Cloudflare CLI

Cloudflare CLI 1.0.0-beta.16 新增 cf docs search 命令，可在终端检索官方文档并返回最多五条 JSON 结果。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-10-16-docs-search/)

## 内容

Cloudflare CLI `1.0.0-beta.16` includes `cf docs search`, so you and your coding agent can find Cloudflare documentation without leaving the terminal. Search for guides, tutorials, and examples across Cloudflare products.

To install or update to the latest release:

npmyarnpnpmbun

```
npm install --global cf@latest
```

```
yarn global add cf@latest
```

```
pnpm add --global cf@latest
```

```
bun add --global cf@latest
```

Describe what you want to do, or ask a question:

```
cf docs search "proxy a DNS record"
cf docs search "rate limit requests with WAF"
cf docs search "schedule a worker"
```

The command searches live Cloudflare documentation and returns up to five ranked JSON results. Each result includes a title, description, and documentation URL. An Internet connection is required.

![Terminal demo of Cloudflare CLI beta-16 searching DNS and WAF documentation](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=1280,height=720,format=webp/_astro/docs-search-demo.cWBK3YBx.gif)

Agents can parse the results and fetch a complete page as Markdown. For example, use `jq` to select the first result, then request its URL with the `Accept: text/markdown` header:

```
url=$(cf docs search "proxy a DNS record" | jq -r '.[0].url')
curl -H "Accept: text/markdown" "$url"
```

This release also standardizes generated command names to kebab-case. For example, `cf accounts billing getCredits` becomes `cf accounts billing get-credits`. For the full list of breaking command and flag changes, refer to the [Cloudflare CLI release notes ↗︎](https://github.com/cloudflare/cf/blob/main/packages/cli/CHANGELOG.md).

For more information, refer to [Find Cloudflare documentation with a coding agent](https://developers.cloudflare.com/cf/agents/#find-cloudflare-documentation).
