---
title: "Add cf-cli skill for the Cloudflare CLI (#219)"
source: "Cloudflare skills"
category: "Developer"
score: 60
published: "2026-10-13T01:05:04+08:00"
link: "https://github.com/cloudflare/skills/commit/d7de3907f8ed32b23a6a71beeb2a0c774dfef4e1"
tags: ["cf-cli", "Cloudflare CLI", "skill"]
---

# Add cf-cli skill for the Cloudflare CLI (#219)

Cloudflare skills仓库新增cf CLI的agent skill，含安装登录与安全执行指引。

[阅读原文](https://github.com/cloudflare/skills/commit/d7de3907f8ed32b23a6a71beeb2a0c774dfef4e1)

## 内容

```
Add cf-cli skill for the Cloudflare CLI (#219)

* Add cf-cli skill for the Cloudflare CLI

Adds a skill for the new cf CLI (npm package cf, beta): install and sign-in
(including --no-browser for remote/agents), command discovery with cf cli search
and cf schema, JSON output contract, safe execution (--dry-run, Aborted. exits 0,
--force review, --local limits), and Wrangler project cautions.

Guidance verified against developers.cloudflare.com/cf pages (get-started,
agents, wrangler, projects, ci); the skill links those pages by markdown route
and keeps duplication minimal per CONTRIBUTING.

* cf-cli: choose the CLI for every project state; cover commands cf does not support yet

Add a routing rule for projects with cloudflare.config.ts, a Wrangler
configuration file, or neither, following Use cf with coding agents.
Running cf migrate is now the user's call rather than a required first
step. Document the npx wrangler workaround for tail and secret put
from the Wrangler to cf reference, and list cf-cli in the README.

---------

Co-authored-by: Kylie Czajkowski <kczajkowski@cloudflare.com>
```
