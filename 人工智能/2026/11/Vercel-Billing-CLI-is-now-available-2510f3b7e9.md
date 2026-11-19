---
title: "Vercel Billing CLI is now available"
source: "Vercel News"
category: "人工智能"
score: 60
published: "2026-11-19T13:00:00+08:00"
link: "https://vercel.com/changelog/vercel-billing-cli-is-now-available"
tags: ["Vercel CLI", "账单管理", "开发者工具"]
---

# Vercel Billing CLI is now available

Vercel CLI 新增 billing 命令组，可在命令行查看账单概览、下载发票并预览待付费用。

[阅读原文](https://vercel.com/changelog/vercel-billing-cli-is-now-available)

## 内容

You can now check your team’s billing overview, review and download invoices, and preview upcoming charges with the [Vercel CLI](https://vercel.com/docs/cli/billing). All billing commands, including usage, contracts, and budgets, are now grouped under `vercel billing`.

Billing overview and invoice history are available on all plans, subject to your team’s existing billing permissions. Upcoming invoice estimates require an active paid subscription.

### Billing overview

Check your team’s plan, billing status, billing cycle, balance due, and overdue invoices:

In CLI 65.17.0 and later, this overview also includes configured invoice details such as your billing address, tax ID, and purchase order.

### Invoices and upcoming charges

Use `vercel billing invoices` to review invoices, download PDFs, and preview upcoming charges. For `inspect` and `download`, replace `<INVOICE_ID>` with a full invoice ID from the `list` output:

Upcoming charges are estimates and may change until the end of the billing period.

For scripts and agents, add `--json` to `vercel billing overview` or any `vercel billing invoices` subcommand for structured output.

Existing usage, contract, and budget commands now also use the same prefix:

* `vercel usage` → `vercel billing usage`
* `vercel contract` → `vercel billing contract`
* `vercel budgets` → `vercel billing budgets`

The previous command names continue to work as aliases.

To get started, [update your Vercel CLI](https://vercel.com/docs/cli/upgrade) with `vercel upgrade`. Learn more in the [Billing & Invoices documentation](https://vercel.com/docs/pricing/understanding-my-invoice).

[Read more](https://vercel.com/changelog/vercel-billing-cli-is-now-available)
