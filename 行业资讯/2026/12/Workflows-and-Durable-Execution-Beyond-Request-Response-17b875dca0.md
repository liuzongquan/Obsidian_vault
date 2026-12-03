---
title: "Workflows and Durable Execution: Beyond Request-Response"
source: "ByteByteGo Newsletter"
category: "行业资讯"
score: 65
published: "2026-12-04T00:30:44+08:00"
link: "https://blog.bytebytego.com/p/workflows-and-durable-execution-beyond"
tags: ["持久化执行", "工作流", "状态机"]
---

# Workflows and Durable Execution: Beyond Request-Response

ByteByteGo 讲解长时业务流程中的工作流与持久化执行，涵盖崩溃恢复、幂等去重与编排。

[阅读原文](https://blog.bytebytego.com/p/workflows-and-durable-execution-beyond)

## 内容

Most applications start things with a similar pattern. A client system makes a request, a server does some work, and returns a response. Opening a product page on an e-commerce website or updating the display name on your social media profile both fit this pattern.

In this pattern, the work typically finishes quickly. But there are many other processes that have a much longer life. For example, generating a large file for export might take several minutes. Or the process of setting up a customer account might involve several services. These types of processes must continue even after the original HTTP connection is closed or the server handling it gets restarted.

In this article, we’ll look at these types of processes in detail. They typically involve workflows and durable execution principles. Here’s what we’ll cover:

* The common approach
* The simplest workflow
* How state machines make workflows easier
* How workflows can continue after a crash
* How to deal with duplicates
* How recovery happens in workflows
* The role of a person in a workflow
* Workflow orchestration or choreography

[![](https://substackcdn.com/image/fetch/$s_!Ll0P!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F7da17039-835d-4e56-9eea-04887d7f4476_2650x3068.png)](https://substackcdn.com/image/fetch/$s_!Ll0P!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F7da17039-835d-4e56-9eea-04887d7f4476_2650x3068.png)

## The Common Approach

[Read more](https://blog.bytebytego.com/p/workflows-and-durable-execution-beyond)
