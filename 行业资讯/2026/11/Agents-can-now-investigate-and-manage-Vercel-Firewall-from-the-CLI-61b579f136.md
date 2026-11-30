---
title: "Agents can now investigate and manage Vercel Firewall from the CLI"
source: "Vercel News"
category: "行业资讯"
score: 68
published: "2026-11-30T13:00:00+08:00"
link: "https://vercel.com/changelog/agents-can-now-investigate-and-manage-vercel-firewall-from-the-cli"
tags: ["Vercel Firewall", "CLI", "Agent"]
---

# Agents can now investigate and manage Vercel Firewall from the CLI

Vercel CLI 支持 Agent 查看防火墙配置与流量并管理托管规则集，改动需审核后发布。

[阅读原文](https://vercel.com/changelog/agents-can-now-investigate-and-manage-vercel-firewall-from-the-cli)

## 内容

The Vercel CLI now lets agents inspect Firewall configuration and traffic, review alerts and bot activity, and configure managed rulesets.

### Investigate traffic

From a project directory linked with `vercel link`, run:

Each command supports `--json` for structured output.

### Configure managed rulesets

`vercel firewall managed-rulesets` lets agents turn the OWASP Core Ruleset, Bot Protection, and AI Bots on or off, and change actions for individual rule groups. On Pro, the OWASP Core Ruleset requires a [Priority project](https://vercel.com/docs/vercel-firewall/priority-projects).

Changes are staged as drafts. Review them with `vercel firewall diff`; `vercel firewall publish` makes them live only after you approve them.

### Get started

Update to the latest Vercel CLI and install the [Vercel Firewall skill](https://github.com/vercel/vercel-plugin/tree/main/skills/vercel-firewall) for your coding agent:

Learn more in the [Vercel Firewall CLI reference](https://vercel.com/docs/cli/firewall).

[Read more](https://vercel.com/changelog/agents-can-now-investigate-and-manage-vercel-firewall-from-the-cli)
