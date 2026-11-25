---
title: "Workers for Platforms - Dispatch namespace names now follow Worker naming rules"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 62
published: "2026-11-25T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-11-25-dispatch-namespace-naming-rules/"
tags: ["dispatch命名", "Workers for Platforms"]
---

# Workers for Platforms - Dispatch namespace names now follow Worker naming rules

Cloudflare要求新建dispatch namespace名称须遵循Worker命名规则，仅允许小写字母、数字、下划线和短横线，旧命名空间不受影响。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-11-25-dispatch-namespace-naming-rules/)

## 内容

New [dispatch namespace](https://developers.cloudflare.com/cloudflare-for-platforms/workers-for-platforms/how-workers-for-platforms-works/#dispatch-namespace) names must:

* Use only lowercase letters, numbers, underscores (`_`), and dashes (`-`).
* Start with a letter, number, or underscore.
* Be 256 characters or fewer.

Previously, namespace names could contain characters such as `/`, `%`, spaces, and uppercase letters. Some of these characters could cause API requests to read, deploy, or delete Workers in the namespace to fail.

**What changes:**

* `POST` requests to the [dispatch namespace API](https://developers.cloudflare.com/api/resources/workers_for_platforms/subresources/dispatch/subresources/namespaces/methods/create/) return a `400` error with code `100120` if `name` does not meet these requirements:

  ```
  Invalid dispatch namespace name. Ensure it does not already exist and uses only lowercase letters, numbers, underscores and dashes (do not start with a dash).
  ```
* `wrangler dispatch-namespace create` returns the same `100120` error.
* Terraform applies that create a `cloudflare_workers_for_platforms_dispatch_namespace` resource with an invalid `name` fail.

Existing namespaces are not affected.

These are the same naming rules that apply to Worker names.

For more information, refer to [How Workers for Platforms works](https://developers.cloudflare.com/cloudflare-for-platforms/workers-for-platforms/how-workers-for-platforms-works/#dispatch-namespace).
