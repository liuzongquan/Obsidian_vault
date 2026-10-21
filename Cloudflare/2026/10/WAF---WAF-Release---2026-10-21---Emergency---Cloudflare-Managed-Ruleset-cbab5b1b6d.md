---
title: "WAF - WAF Release - 2026-10-21 - Emergency - Cloudflare Managed Ruleset"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 60
published: "2026-10-21T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-10-21-emergency-waf-release-cfmr/"
tags: ["Cloudflare WAF", "托管规则集", "异常请求检测"]
---

# WAF - WAF Release - 2026-10-21 - Emergency - Cloudflare Managed Ruleset

Cloudflare紧急为托管规则集新增4条异常请求检测规则，2条拦截2条记录。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-10-21-emergency-waf-release-cfmr/)

## 内容

This emergency release adds four rules to the Cloudflare Managed Ruleset to detect anomalous request patterns. Two rules block matching requests, and two log matches without blocking.

| Ruleset | Rule ID | Legacy Rule ID | Description | Previous Action | New Action | Comments |
| --- | --- | --- | --- | --- | --- | --- |
| Cloudflare Managed Ruleset | ...c438d5dd | N/A | Generic Rules - Anomalous Execution - 1 | N/A | Block | This is a new detection. |
| Cloudflare Managed Ruleset | ...0a0c2f64 | N/A | Generic Rules - Anomalous Execution - 2 | N/A | Log | This is a new detection. |
| Cloudflare Managed Ruleset | ...545d163c | N/A | Generic Rules - Anomalous Execution - 3 | N/A | Block | This is a new detection. |
| Cloudflare Managed Ruleset | ...212afcc9 | N/A | Generic Rules - Anomalous Execution - 4 | N/A | Log | This is a new detection. |

For more information, refer to [WAF Managed Rules](https://developers.cloudflare.com/waf/managed-rules/).
