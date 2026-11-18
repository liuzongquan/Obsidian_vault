---
title: "WAF - WAF Emergency Release - 2026-11-18"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 62
published: "2026-11-18T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-11-18-emergency-waf-release/"
tags: ["Cloudflare WAF", "Java4Shell", "CVE-2026-114938"]
---

# WAF - WAF Emergency Release - 2026-11-18

Cloudflare WAF紧急发布6条针对Java4Shell漏洞的畸形Base64检测规则，默认以日志模式部署。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-11-18-emergency-waf-release/)

## 内容

This release introduces 6 new malformed base64 Cloudflare Managed Ruleset detections for Java4Shell CVE-2026-114938. The rules are being deployed in log mode by default (in lieu of False Positive risk) and can be overridden if needed with supplementary information around the same available through blog post [How Cloudflare WAF helps protect against Java4Shell (CVE-2026-114938) ↗︎](https://blog.cloudflare.com/java4shell-waf-protection/).

| Ruleset | Rule ID | Legacy Rule ID | Description | Previous Action | New Action | Comments |
| --- | --- | --- | --- | --- | --- | --- |
| Cloudflare Managed Ruleset | ...4d718bf4 | N/A | Java4Shell - Malformed Base64 Header - CVE-2026-114938 | N/A | Log | This is a new detection. |
| Cloudflare Managed Ruleset | ...2337b51d | N/A | Java4Shell - Malformed Base64 Query Value - CVE-2026-114938 | N/A | Log | This is a new detection. |
| Cloudflare Managed Ruleset | ...e5e5836c | N/A | Java4Shell - Malformed Base64 Body Value - CVE-2026-114938 | N/A | Log | This is a new detection. |
| Cloudflare Managed Ruleset | ...6fd6f152 | N/A | Java4Shell - Malformed Base64 Path Segment - CVE-2026-114938 | N/A | Log | This is a new detection. |
| Cloudflare Managed Ruleset | ...5a25d991 | N/A | Java4Shell - Malformed Base64url JWT Component - CVE-2026-114938 | N/A | Log | This is a new detection. |
| Cloudflare Managed Ruleset | ...67d74ebb | N/A | Java4Shell - Malformed Base64 WebAuthn Value - CVE-2026-114938 | N/A | Log | This is a new detection. |
