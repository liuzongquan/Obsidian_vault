---
title: "Centralized firewall management now in public beta"
source: "Vercel News"
category: "行业资讯"
score: 60
published: "2026-11-30T08:00:00+08:00"
link: "https://vercel.com/changelog/centralized-firewall-management-now-in-public-beta"
tags: ["Vercel防火墙", "集中管理", "共享规则"]
---

# Centralized firewall management now in public beta

Vercel为企业客户推出集中式防火墙管理公测，可在团队层统一下发共享规则、IP列表和托管规则集。

[阅读原文](https://vercel.com/changelog/centralized-firewall-management-now-in-public-beta)

## 内容

Centralized firewall management is now in public beta for Enterprise customers. You can configure shared rules in the [Vercel Firewall](https://vercel.com/docs/vercel-firewall), and they are applied automatically to all projects in a team.

Previously, shared rules had to be copied into each project. Now you can define rules centrally via the dashboard or CLI, and every project is protected under those policies.

## How it works

Centralized configuration adds a layer of team-level rule management on top of project-level rules. Projects keep their own rules, and centralized policies add:

* **Shared rules that run before project rules:** the centralized policy sets the conditions and the action, and every project enforces them. A project can't override, disable, or bypass shared rules that run before project rules. Use this for policies every project must follow, such as blocking a set of IPs or challenging traffic from a region.
* **Shared rules that run after project rules:** the centralized policy defines the conditions once and can set a default action. Each project can use the default action, pick its own action, or opt out. Use this when projects share conditions but need different actions or rollout timing.
* **Lists:** reusable IP addresses and CIDR ranges that any team or project rule can reference. Updating a list updates every rule that uses it.
* **Shared conditions:** reusable groups of match criteria, such as paths or hosts, that any rule can reference.
* **Managed rulesets:** turn on rulesets like the OWASP Core Ruleset for every project at once. When the team and a project set different actions, the stricter one applies.

## Get started

In the dashboard:

1. Open the **Firewall** page on [your team's dashboard](https://vercel.com/d?to=%2F%5Bteam%5D%2F%7E%2Ffirewall&title=Go+to+Team+Firewall).
2. Add a shared rule, list, or managed ruleset.
3. Select **Review Changes**, then **Publish**.

From the [Vercel CLI](https://vercel.com/docs/cli/firewall), pass `--team-level` to `vercel firewall` commands to create and manage team-level rules. No linked project is required.

Centralized firewall management is available to Enterprise teams with Vercel Enterprise Defense.

Learn more in the Vercel Firewall [documentation](https://vercel.com/docs/vercel-firewall/vercel-waf/team-configuration).

[Read more](https://vercel.com/changelog/centralized-firewall-management-now-in-public-beta)
