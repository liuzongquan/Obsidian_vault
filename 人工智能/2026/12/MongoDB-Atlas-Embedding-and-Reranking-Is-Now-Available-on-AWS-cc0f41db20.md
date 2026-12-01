---
title: "MongoDB Atlas Embedding and Reranking Is Now Available on AWS"
source: "MongoDB Blog"
category: "人工智能"
score: 72
published: "2026-12-02T02:05:41+08:00"
link: "https://www.mongodb.com/company/blog/product-release-announcements/atlas-embedding-reranking-now-available-on-aws"
tags: ["Voyage AI", "AWS推理", "Atlas向量检索"]
---

# MongoDB Atlas Embedding and Reranking Is Now Available on AWS

MongoDB 宣布 Voyage AI 嵌入与重排序模型在 AWS 上公开预览，可在 Atlas 内直接调用推理。

[阅读原文](https://www.mongodb.com/company/blog/product-release-announcements/atlas-embedding-reranking-now-available-on-aws)

## 内容

If your applications run on Amazon Web Services (AWS), your AI retrieval stack can now run there too. [Voyage AI](https://www.mongodb.com/products/platform/ai-search-and-retrieval) by MongoDB models are now available on AWS in public preview through the Embedding and Reranking API Service on MongoDB Atlas and Automated Embedding in Atlas Vector Search, so embedding and reranking inference can happen alongside your [MongoDB Atlas](https://www.mongodb.com/products/platform/atlas-database) clusters on AWS.

You can use AWS inference in two ways: call the API directly with an AWS-scoped key, or turn on Automated Embedding in Vector Search and let MongoDB Atlas run inference on AWS for you, with no embedding pipeline, keys, or endpoints to manage.

For many teams, AWS is where everything else already lives: the applications, the data, and the procurement agreements. If you buy Atlas through AWS Marketplace or count your Atlas spend toward an AWS commitment, usage on the AWS data plane draws down your AWS committed spend, so retrieval for your AI applications fits into the budget and billing relationship you already have. It's the same serverless, pay-per-token experience, with no additional vendor to manage.

## Choose where inference runs

When you create a Model API Key in MongoDB Atlas, you can now scope it to AWS. Point your application at aws.ai.mongodb.com, and Atlas keeps all request processing within the AWS scope. If you don't need to choose a cloud provider, ai.mongodb.com remains the default, and everything you've built so far keeps working as is.

Teams that need to enforce these choices across an organization can do so using Atlas Resource Policies, which enables admins to restrict key creation to a specific cloud. MongoDB Atlas tags usage by cloud provider, so you can filter your metrics and billing the same way you make your architecture decisions.

**Figure 1.** The "Create Model API Key" configuration screen in MongoDB Atlas.

## Automated Embedding with inference on AWS

If you're using Automated Embedding in Atlas Vector Search, you don't need to manage keys or endpoints to take advantage of this. You can set the inference option in your Automated Embedding configuration, and Atlas generates embeddings on AWS as your documents are ingested and when you issue your queries. The inference cloud provider can be set when the index is first created or updated after initial creation, meaning that no changes to your application code are necessary.

**Figure 2.** The "Automated Embedding Configuration" settings page in MongoDB Atlas Vector Search.
