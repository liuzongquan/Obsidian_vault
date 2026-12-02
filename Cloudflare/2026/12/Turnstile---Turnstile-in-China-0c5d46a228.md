---
title: "Turnstile - Turnstile in China"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 70
published: "2026-12-02T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-12-02-turnstile-in-china/"
tags: ["Turnstile", "中国节点", "验证提速10倍"]
---

# Turnstile - Turnstile in China

Cloudflare Turnstile中国区域上线，验证与令牌校验走境内端点，跨境调用消除、速度提升约10倍，需企业版。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-12-02-turnstile-in-china/)

## 内容

Turnstile in China is now available. Challenges and token validation use endpoints within Mainland China, eliminating cross-border network calls and making Turnstile 10x faster. For businesses serving customers in China, that means less waiting during signups, logins, and other protected interactions.

Turnstile in China is included with the [Turnstile Enterprise plan](https://developers.cloudflare.com/turnstile/plans/). To get Turnstile Enterprise, contact your account team. A China Network subscription is not required.

When creating a widget, select **China** as its region via the [dashboard](https://developers.cloudflare.com/turnstile/get-started/widget-management/dashboard/), [API](https://developers.cloudflare.com/turnstile/get-started/widget-management/api/), or [Terraform](https://developers.cloudflare.com/turnstile/get-started/widget-management/terraform/). You cannot change the region after creating the widget.

For example, select **China** for your **Widget region** in the dashboard:

![Widget region options in the dashboard and a warning that the region cannot be changed after creation](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=622,height=325,format=webp/_astro/china-widget-region.l_ACJ1Fx.png)

Or set `region` to `china` if using the API:

```
{
	"name": "Widget for China Domains",
	"domains": ["example.cn"],
	"mode": "managed",
	"region": "china"
}
```

During implementation, use the China-hosted script for client-side rendering and the China Siteverify endpoint on the same domain for server-side token validation.

China client-side scripthtml

```
<script
	src="https://challenges.cloudflare-cn.com/turnstile/v0/api.js"
	async
	defer
></script>
```

China Siteverify requestshell

```
curl https://challenges.cloudflare-cn.com/turnstile/v0/siteverify \
  --request POST \
  --data-urlencode "secret=YOUR_SECRET_KEY" \
  --data-urlencode "response=TOKEN_FROM_WIDGET"
```

For implementation guidance, refer to [Turnstile in China](https://developers.cloudflare.com/turnstile/get-started/turnstile-in-china/).
