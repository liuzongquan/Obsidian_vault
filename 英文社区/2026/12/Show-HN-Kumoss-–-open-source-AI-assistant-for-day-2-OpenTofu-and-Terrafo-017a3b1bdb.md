---
title: "Show HN: Kumoss – open-source AI assistant for day-2 OpenTofu and Terraform"
source: "Hacker News · AI（hnrss 第三方聚合）"
category: "英文社区"
score: 66
published: "2026-12-01T22:25:53+08:00"
link: "https://news.ycombinator.com/item?id=50715425"
tags: ["Kumoss", "Terraform", "AI助手"]
---

# Show HN: Kumoss – open-source AI assistant for day-2 OpenTofu and Terraform

Inditex 开源 Kumoss，用自然语言生成 Terraform/OpenTofu 变更并跑 plan、校验策略与漂移，最终提交 PR。

[阅读原文](https://news.ycombinator.com/item?id=50715425)

## 内容

GitHub - InditexTech/kumoss: Kumoss is a developer-first assistant and harness for day-2 cloud infra…

Disclosure: I work on Kumoss at Inditex.

We built Kumoss for Day-2 infrastructure changes that don’t fit an existing module or golden path.

The workflow is:
- The user describes the change intent in natural language, and Kumoss works in the project’s existing repo.
- Generates the Terraform or Opentofu code from the request intent based on your standards and architecture.
- Run a plan and iterates any error till the plan OK.
- Check the plan against your standards, including OPA/Rego policies.
- Check affected resources for drift and update the code transparently to match what’s deployed .
- Open a PR with a report of the changes, their impact, and estimated cost.
- High-impact changes or policy failures can be held for administrator review. A person triggers the apply.

Kumoss supports AWS, Azure, Google Cloud, OCI, Kubernetes, and VMware providers and integrates with any authz/authn, organization standards, git providers or repo structure.

It’s open source under Apache 2.0, and anyone can try locally with Docker Compose.

Code: <https://github.com/InditexTech/kumoss>
Docs: <https://inditextech.github.io/kumoss/>

---

Comments URL: <https://news.ycombinator.com/item?id=50715425>

Points: 1

# Comments: 0
