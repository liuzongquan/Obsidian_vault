---
title: "Workers, BYOIP, Bots - Workers subrequests now preserve context for BYOIP destinations"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 62
published: "2026-10-13T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-10-13-byoip-workers-subrequest-context/"
tags: ["BYOIP", "Workers", "Bot管理"]
---

# Workers, BYOIP, Bots - Workers subrequests now preserve context for BYOIP destinations

Cloudflare修复Workers子请求访问BYOIP目标时的上下文保留问题，恢复Bot管理与安全规则正确评估。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-10-13-byoip-workers-subrequest-context/)

## 内容

Cloudflare now preserves Workers context when a subrequest targets a Cloudflare-proxied hostname using [Bring Your Own IP (BYOIP)](https://developers.cloudflare.com/byoip/). These requests are identified as Cloudflare-to-Cloudflare traffic instead of external Internet traffic.

Previously, some BYOIP subrequests could lose Workers context and original client signals. This could cause security rules to behave unexpectedly, Bot Management to evaluate an internal Cloudflare connection instead of the original client, or affected requests to return false `403` responses.

Workers subrequests to BYOIP destinations now preserve the [`CF-Worker`](https://developers.cloudflare.com/fundamentals/reference/http-headers/#cf-worker) header and [`cf.worker.upstream_zone`](https://developers.cloudflare.com/ruleset-engine/rules-language/fields/reference/cf.worker.upstream_zone/) field. This supports consistent security rule evaluation across same-zone and cross-zone subrequests.

[Bot Management fields](https://developers.cloudflare.com/bots/reference/bot-management-variables/#o2o-and-subrequests) on the destination zone now represent the original end-user connection for affected BYOIP subrequests. Bot scores, verified bot status, and JA3/JA4 fingerprints no longer represent the internal connection between Cloudflare services.

Customers benefit from consistent security rule evaluation, accurate Bot Management results, and fewer unexpected failures when Workers access BYOIP-backed hostnames. The improvement is automatic and requires no configuration changes.

For more information, refer to [Cloudflare BYOIP](https://developers.cloudflare.com/byoip/) and [Workers subrequests](https://developers.cloudflare.com/workers/platform/limits/#subrequests).
