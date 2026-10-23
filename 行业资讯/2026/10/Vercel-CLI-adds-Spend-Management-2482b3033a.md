---
title: "Vercel CLI adds Spend Management"
source: "Vercel News"
category: "行业资讯"
score: 72
published: "2026-10-24T05:44:00+08:00"
link: "https://vercel.com/changelog/vercel-cli-adds-spend-management"
tags: ["Vercel CLI", "预算管理", "部署暂停"]
---

# Vercel CLI adds Spend Management

Vercel CLI 新增 Spend Management 命令，可查看和设置团队按需预算并查询告警历史，配合 --pause 可在支出达到 100% 时暂停生产部署。

[阅读原文](https://vercel.com/changelog/vercel-cli-adds-spend-management)

## 内容

You can now view and manage your team's [Spend Management](https://vercel.com/docs/spend-management) budget from the Vercel CLI. Run `vercel budgets` and you, or the scripts and agents you run, get back your current spend and the active budget.

### View, set, and remove a budget

This is the same On-Demand Budget shown in your team's billing settings. Setting a budget does not stop usage on its own. The `--pause` flag pauses production deployments of all projects when spend reaches 100%.

### List budget alert history

You can now see your budget alert history. Run `vercel budgets alerts` for the full log, filtered with `--since`, `--until`, `--limit`, and `--json`. A bare `vercel budgets` prints the three most recent alerts.

Managing budgets requires the **Owner** or **Billing** role. Spend Management is available at no additional cost to Pro teams and to Enterprise teams on the Flexible Commitment plan.

Full reference now available in the `vercel budgets` [CLI reference](https://vercel.com/docs/cli/budgets). Read more about [Spend Management](https://vercel.com/docs/spend-management).

[Read more](https://vercel.com/changelog/vercel-cli-adds-spend-management)
