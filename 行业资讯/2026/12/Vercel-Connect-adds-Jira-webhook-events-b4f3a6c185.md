---
title: "Vercel Connect adds Jira webhook events"
source: "Vercel News"
category: "行业资讯"
score: 66
published: "2026-12-04T08:00:00+08:00"
link: "https://vercel.com/changelog/vercel-connect-adds-jira-webhook-events"
tags: ["Jira", "Webhook", "Vercel"]
---

# Vercel Connect adds Jira webhook events

Vercel Connect 新增 Jira Cloud Webhook 触发，覆盖全部 20 类事件并自动续期。

[阅读原文](https://vercel.com/changelog/vercel-connect-adds-jira-webhook-events)

## 内容

[Vercel Connect](https://vercel.com/docs/connect) now supports webhook triggers for [Jira](https://vercel.com/connect/jira). Connect registers the webhook with Jira Cloud, verifies each event, and forwards it to your project.

Triggers cover all 20 Jira dynamic webhook events across issues, comments, sprints, and project versions. Normally, webhooks stay active in Jira for only 30 days, but Connect uses your token to renew them automatically.

To enable triggers from the CLI, pass your Jira site ID, JQL filter, and events in a file with `--trigger-input`, then attach a project to receive them. Run `vercel connect create jira --help --json` to see the fields the file expects.

Read the [Connect triggers documentation](https://vercel.com/docs/connect/concepts/triggers) and the Vercel Connect [CLI reference](https://vercel.com/docs/cli/connect) to get started.

[Read more](https://vercel.com/changelog/vercel-connect-adds-jira-webhook-events)
