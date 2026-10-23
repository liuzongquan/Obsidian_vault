---
title: "Flagship - Target Flagship feature flags with structured evaluation context"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 70
published: "2026-10-23T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-10-23-structured-evaluation-context/"
tags: ["Cloudflare Flagship", "特性开关", "结构化上下文"]
---

# Flagship - Target Flagship feature flags with structured evaluation context

Cloudflare Flagship 特性开关支持在评估上下文中传入嵌套对象、数组与 null，可直接按嵌套属性与标签定向，并兼容 Workers 绑定、REST API 及 OpenFeature SDK 0.6.0。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-10-23-structured-evaluation-context/)

## 内容

[Flagship](https://developers.cloudflare.com/flagship/) supports nested objects, arrays, and `null` in evaluation context. Pass user profiles and tag lists directly, then target nested attributes without flattening your application data.

For example, pass a profile and tags when evaluating a flag through the Workers binding:

```
const enabled = await env.FLAGS.getBooleanValue("new-checkout", false, {
	targetingKey: "user-42",
	profile: { plan: "enterprise" },
	tags: ["beta", "early-access"],
});
```

```
const enabled = await env.FLAGS.getBooleanValue("new-checkout", false, {
	targetingKey: "user-42",
	profile: { plan: "enterprise" },
	tags: ["beta", "early-access"],
});
```

A targeting rule can combine `profile.plan equals "enterprise"` with `tags has "beta"` to serve the feature to enterprise users in the beta group. Use dot-separated paths for nested attributes and the `has` and `not_has` operators for array membership. Percentage rollouts can also use a nested identifier, such as `profile.id`, for consistent user assignment.

Structured context works through the Workers binding, the evaluation REST API with a JSON `POST` body, and the TypeScript, Python, and Go OpenFeature SDKs from version `0.6.0`. The SDKs automatically use `POST` when HTTP evaluation requires structured context.

Refer to [targeting rules](https://developers.cloudflare.com/flagship/targeting/), the [evaluation API](https://developers.cloudflare.com/flagship/reference/evaluation-api/), and [SDK context support](https://developers.cloudflare.com/flagship/sdk/#context-support) for usage and supported values.
