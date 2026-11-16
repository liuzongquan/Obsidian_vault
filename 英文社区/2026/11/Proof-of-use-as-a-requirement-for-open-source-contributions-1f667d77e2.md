---
title: "\"Proof of use\" as a requirement for open source contributions?"
source: "Lobsters · AI"
category: "英文社区"
score: 62
published: "2026-11-17T06:25:45+08:00"
link: "https://lobste.rs/s/ki1l5r/proof_use_as_requirement_for_open_source"
tags: ["proof of use", "开源贡献", "AI slop"]
---

# "Proof of use" as a requirement for open source contributions?

开源维护者提出以‘proof of use’筛选AI生成的低价值PR，要求贡献者证明实际依赖。

[阅读原文](https://lobste.rs/s/ki1l5r/proof_use_as_requirement_for_open_source)

## 内容

As an open source maintainer, I get a lot of AI slop PRs. Some of these have genuine value. Most address edge cases that almost never occur in real life. It's not that they're not fixing real problems, it's that they're fixing problems that nobody is ever likely to encounter.

I'm experimenting with "proof of use" as a requirement for submissions. Specifically, you need to show me that your project that depends on my project before I'll look at your PR.

"Proof of use" can be an existing open source project that imports mine (show me the git history!) or a clear description starting with "in our closed source project in production, we found that...".

The specific problem that I want to address is ensuring that contributions from people genuinely depending on my software are handled, while filtering out the OpenClaw/Github green square farming/drive-by LLM noise.

What are lobste.rs's thoughts on this?
