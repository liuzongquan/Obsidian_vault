---
title: "EP230: RAG vs Agentic RAG"
source: "ByteByteGo Newsletter"
category: "行业资讯"
score: 72
published: "2026-10-24T23:30:37+08:00"
link: "https://blog.bytebytego.com/p/ep230-rag-vs-agentic-rag"
tags: ["RAG", "Agentic RAG", "系统设计"]
---

# EP230: RAG vs Agentic RAG

ByteByteGo 系统设计周刊对比 RAG 与 Agentic RAG 的检索流程差异。

[阅读原文](https://blog.bytebytego.com/p/ep230-rag-vs-agentic-rag)

## 内容

## [Build for the long run. (Sponsored)](https://go.bytebytego.com/inngest_102426)

[![](https://substackcdn.com/image/fetch/$s_!1Y5e!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ffd562cf9-633a-4f15-952b-3a4dc208c461_2045x992.png)](https://go.bytebytego.com/inngest_102426)

Long-running agents need endurance.

They must endure waiting for users, and weather tool failures. They must take each new jump in model intelligence in stride.

Inngest makes long-running agents durable, observable and improvable over time.

Check out their generous free tier and a sleek local dev server for testing your workflows.

[Build for the long run with Inngest](https://go.bytebytego.com/inngest_102426)

---

This week’s system design refresher:

* Top 5 AI Building Blocks Every Engineer Should Know (Youtube Video)
* RAG vs Agentic RAG
* OAuth (authorization) + OIDC (authentication layer)
* Understanding the Linux Directory Structure

---

## Top 5 AI Building Blocks Every Engineer Should Know

---

## RAG vs Agentic RAG

[![Image](https://substackcdn.com/image/fetch/$s_!kwn1!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F406f8bb0-c31d-4fdf-a4b4-ec8242af7c33_2484x3002.png "Image")](https://substackcdn.com/image/fetch/$s_!kwn1!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F406f8bb0-c31d-4fdf-a4b4-ec8242af7c33_2484x3002.png)

RAG is a technique that combines information retrieval with an LLM to generate answers. Here is how RAG works at a high level:

* A user asks a question to the application.
* The retrieval system fetches the relevant information from a knowledge base.
* The application adds that information to the prompt.
* The LLM uses that context to generate an answer.

RAG usually follows a predefined retrieval process. The quality of its results depends on the accuracy of the retrieved context.

Agentic RAG follows a different approach. Instead of retrieving once, an agent can repeatedly fetch and evaluate information until it has enough evidence to generate an answer. Here is how it typically works:

* An agent selects the right tools based on the task.
* Those tools can search documents, APIs, databases, or the web.
* The fetched evidence is then checked if it is sufficient for the task.
* If it is not, the agent can adjust its search or choose a different tool.
* Once sufficient evidence is achieved, LLM uses that context to generate an answer.

---

## [Thank You, Open Source Maintainers (Sponsored)](https://go.bytebytego.com/sentry_102426)

[![](https://substackcdn.com/image/fetch/$s_!z6AI!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F32a28301-036b-4215-bbc3-68be5a82fcee_1080x1080.png)](https://go.bytebytego.com/sentry_102426)

Open source is the foundation of nearly everything we build, and the maintainers behind it make it possible. The good news: the movement to support them is growing.

Two years ago, the Open Source Pledge set out to make paying maintainers the norm. Today, 37 member companies have paid $8.4M to maintainers and foundations, and every new member adds to that momentum.

See how Sentry put $1M to work this year, or join the Pledge and be part of what’s next.

[Learn more](https://go.bytebytego.com/sentry_102426)

---

## OAuth (authorization) + OIDC (authentication layer)

If you want to show Google Calendar events inside your Slack channel, it will require permission to read your calendar. How would you let Slack access your calendar without giving Slack your Google password?

[![Image](https://substackcdn.com/image/fetch/$s_!0jRI!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F2557767f-78ba-4262-af26-7d924110f1c0_2484x3002.png "Image")](https://substackcdn.com/image/fetch/$s_!0jRI!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F2557767f-78ba-4262-af26-7d924110f1c0_2484x3002.png)

This is where OAuth 2.0 comes into the picture. Slack basically never sees your Google password. It lets an app access a protected resource on your behalf without knowing your credentials.

Basically OAuth 2.0 handles authorization. In Slack’s case, it will send you to Google’s authorization server, where you will login and give Slack permission to access your calendar. Google gives you the authorization code, and Slack will exchange that code for access\_token.

If Slack also wants to authenticate the identity of the person requesting the access to Google Calendar, you will need OIDC for that. The OIDC handles authentication and sits on top of OAuth 2.0.

OAuth answers what you’re allowed to touch, while OIDC answers who you are. In addition to the access\_token returned by the authorization server, this time, it will also send an id\_token, a signed JWT which basically tells Slack who just signed in.

---

## Understanding the Linux Directory Structure

The linux directory structure starts with the root directory "/". Let’s navigate to the directory structure of linux.

[![Image](https://substackcdn.com/image/fetch/$s_!eut4!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8ba580b5-8ba1-4e11-96a9-66430ec89ed6_2360x2960.png "Image")](https://substackcdn.com/image/fetch/$s_!eut4!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8ba580b5-8ba1-4e11-96a9-66430ec89ed6_2360x2960.png)

The kernel image and bootloader files are stored in the "boot" directory. Your hard disk partitions and device related files are located in the “dev” directory.

All your programs and libraries are stored in "bin", "sbin", "usr", and "lib" directories. Like, your installed software is located in the "usr" directory. Ever wondered where ls, cp, and cat commands are? "bin" is the directory that holds those essential commands.

System-wide configuration goes in "etc", and "var" holds data that changes as the system runs, which is where you'll find your logs.

If you have a USB drive, it gets mounted in “bin” folder. For any external drive that you want to mount temporarily on your linux machine, "media" is the directory for it. If you have multiple user accounts, "home" is the directory for each user in your linux system.
