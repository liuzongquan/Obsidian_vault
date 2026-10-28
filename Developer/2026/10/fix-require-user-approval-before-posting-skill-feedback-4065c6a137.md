---
title: "fix: require user approval before posting skill feedback"
source: "Cloudflare skills"
category: "Developer"
score: 60
published: "2026-10-28T06:27:50+08:00"
link: "https://github.com/cloudflare/skills/commit/29de2b2f187f5ddbcbac048d1a480298e76d619a"
tags: ["Agent技能", "用户确认", "反馈流程"]
---

# fix: require user approval before posting skill feedback

修复Agent技能反馈流程，发布前需展示标题与正文并获得用户确认。

[阅读原文](https://github.com/cloudflare/skills/commit/29de2b2f187f5ddbcbac048d1a480298e76d619a)

## 内容

```
fix: require user approval before posting skill feedback

The steps went from drafting straight to `gh issue create`, so an agent
could treat the user's agreement to send feedback as approval to post
text they had not seen. Add a review step that shows the exact title and
body and asks a yes/no question before submitting.

Also list what must not go into a public issue (credentials, resource
IDs, personal data, internal hostnames, private code) and make the
opening reminder firmer.
```
