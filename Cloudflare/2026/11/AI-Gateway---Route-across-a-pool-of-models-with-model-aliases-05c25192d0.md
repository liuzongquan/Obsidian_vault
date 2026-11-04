---
title: "AI Gateway - Route across a pool of models with model aliases"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 68
published: "2026-11-04T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-11-04-model-aliases/"
tags: ["AI Gateway", "模型别名", "智能路由"]
---

# AI Gateway - Route across a pool of models with model aliases

Cloudflare AI Gateway支持模型别名，可按顺序回退或智能路由，无需重新部署即可切换模型

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-11-04-model-aliases/)

## 内容

AI Gateway now supports model aliases. A model alias is a pool of models that your application calls by one name, such as `custom/support-fast`. AI Gateway tries the models in the order you set and falls back to the next one if a request fails, or uses smart routing to choose a model for each request.

Because your application only references the alias, you can swap models or change the routing algorithm on your gateway without redeploying. Create and manage aliases on your gateway's **Routing** page, alongside dynamic routes.

To call an alias through the [REST API](https://developers.cloudflare.com/ai-gateway/usage/rest-api/), use its name as the `model`. For example, send this body to `/accounts/{account_id}/ai/run`:

```
{
	"model": "custom/support-fast",
	"input": {
		"messages": [{ "role": "user", "content": "Reply with a short greeting." }]
	}
}
```

Include the `cf-aig-gateway-id` header to select the gateway where you created the alias. Aliases are scoped to individual gateways.

For setup instructions and routing options, refer to [Model aliases](https://developers.cloudflare.com/ai-gateway/features/routing/model-aliases/).
