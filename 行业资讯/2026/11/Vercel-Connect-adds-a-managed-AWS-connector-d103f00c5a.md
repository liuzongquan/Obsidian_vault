---
title: "Vercel Connect adds a managed AWS connector"
source: "Vercel News"
category: "行业资讯"
score: 65
published: "2026-11-30T08:00:00+08:00"
link: "https://vercel.com/changelog/vercel-connect-adds-a-managed-aws-connector"
tags: ["Vercel Connect", "AWS连接器", "OIDC凭证"]
---

# Vercel Connect adds a managed AWS connector

Vercel Connect 新增托管 AWS 连接器，通过 OIDC 换取短期 STS 凭证以访问 Bedrock 等服务。

[阅读原文](https://vercel.com/changelog/vercel-connect-adds-a-managed-aws-connector)

## 内容

[Vercel Connect](https://vercel.com/docs/connect) now has a managed AWS connector. Apps and agents on Vercel can call AWS services like Amazon Bedrock, S3, DynamoDB, and Aurora with short-lived credentials, without storing an AWS access key.

At runtime, apps and agents exchange their OIDC identity for temporary AWS STS credentials, with no keys to rotate. Credentials are scoped to IAM roles, with up to 100 roles per connector, so you can set permissions per app or agent.

AWS connectors can also receive events. Add an SNS topic to a connector's allowlist, and Vercel Connect confirms the subscription with SNS once, then verifies the signature on each message before forwarding it to your project.

### Get started

Create an AWS connector from the [dashboard](https://vercel.com/d?to=%2F%5Bteam%5D%2F~%2Fconnect) or [Vercel CLI](https://vercel.com/docs/cli/connect) and attach it to your project:

type: embedded-entry-inline id: 4bsaFgBxBMpNCWiOg7j2mS

Pass the connector's credentials provider to any AWS client. This example uses Amazon Bedrock with the Vercel AI SDK.

type: embedded-entry-inline id: 7vVcUDgXAvnKzSZjETGqiS

Read the Vercel Connect [documentation](https://vercel.com/docs/connect/services/aws) to set up your first AWS connector.

[Read more](https://vercel.com/changelog/vercel-connect-adds-a-managed-aws-connector)
