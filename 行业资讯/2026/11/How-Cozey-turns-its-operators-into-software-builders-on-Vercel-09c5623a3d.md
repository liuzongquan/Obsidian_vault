---
title: "How Cozey turns its operators into software builders on Vercel"
source: "Vercel News"
category: "行业资讯"
score: 60
published: "2026-11-25T13:00:00+08:00"
link: "https://vercel.com/blog/how-cozey-turns-its-operators-into-software-builders-on-vercel"
tags: ["Vercel", "AI Gateway", "内部工具"]
---

# How Cozey turns its operators into software builders on Vercel

Vercel 案例：加拿大家具公司 Cozey 让仓库、财务、客服员工用编码 Agent 自建应用并部署。

[阅读原文](https://vercel.com/blog/how-cozey-turns-its-operators-into-software-builders-on-vercel)

## 内容

* Employees outside engineering, including warehouse, finance, and support staff, are now building applications and deploying them to Vercel
* Finance uses an app it built to review profit and loss weekly instead of monthly
* Adopting [Vercel Flags](https://vercel.com/docs/flags/vercel-flags) allowed Cozey to retire a separate tool that cost approximately $80,000 annually
* Six projects, including the storefront, use [AI Gateway](https://vercel.com/ai-gateway)

---

[Cozey](https://www.cozey.com/en-us) is a Canadian furniture company that makes modular sofas customers can configure for their homes. It runs its storefront and most of its back-office applications on Vercel. Warehouse, finance, and customer support employees now securely deploy their own apps on that same platform.

## Turning everyday problems into working applications

CEO Fred Aubé encourages employees to solve problems they encounter without waiting for another team to take them on. Sam Morrison, VP of Digital, saw teams reach the limits of what they could prototype in an AI chat. Employees used coding agents to build web apps. With Vercel, they could deploy an app themselves and give coworkers a link to a working tool.

In the warehouse, a coordinator built a live floor plan that shows where boxes sit and what staff are doing. Sam says engineering would not have prioritized that project. Finance built its own app to track profit and loss and now uses it to review performance every week instead of once a month.

A customer support representative built an app that uses AI to generate images of Cozey furniture in a customer’s own room. In October, Cozey planned to make the tool available to shoppers.

Sam says a new app appears almost every week.

## Extending Vercel from the storefront to the business behind it

Sam estimates that the Atmosphere sofa collection alone has about 1.2 million possible configurations. Cozey worked with an agency specializing in Next.js to rebuild its storefront on Vercel. With a custom front end, the team could decide how shoppers explore those options.

Cozey uses [Fluid compute](https://vercel.com/docs/fluid-compute) for functions on the storefront. It runs internal [Python backends](https://vercel.com/blog/python-on-vercel-is-now-generally-available) and the Cozey Operating System, or C.O.S., on Vercel. Teams use C.O.S. to forecast orders, manage warehouse and retail operations, review finances, and track business performance. Operating margin depends in part on how quickly furniture moves from incoming containers to customer shipments.

Each C.O.S. pull request gets a [Vercel Preview Deployment](https://vercel.com/docs/deployments/environments), giving the team a working application to test before release. Cozey’s engineers reported that with caching, builds on Vercel took a couple of minutes. They also share preview links with Fred so he can try changes and give feedback.

The team uses Vercel Flags to control how new features reach users, replacing a separate tool that cost approximately $80,000 annually. After release, performance metrics on Vercel give the team a common reference for checking how applications are running.

When Cozey launched in Australia, the team had regional backend work to do. For the storefront on Vercel, Sam says, “it wasn’t even a conversation.”

## Managing access as more people build

As more employees began building, Cozey needed to manage who could open their applications and who could deploy and maintain them. An employee once deployed an app that anyone on the internet could open. For internal apps that had shipped without appropriate authentication, Sam turned on [access protection on Vercel](https://vercel.com/docs/deployment-protection).

“It saved us from some pretty serious privacy risks,” says Sam.

Cozey uses [single sign-on](https://vercel.com/docs/saml) so members of its Vercel team can sign in with company credentials. The company manages team membership through groups in its employee directory with [Directory Sync](https://vercel.com/docs/directory-sync).

## Giving AI applications a common way to access models

As more teams built with AI, Sam saw them repeating the work of connecting to models. Six Cozey projects, including the storefront, send model requests through [Vercel AI Gateway](https://vercel.com/ai-gateway). Cozey’s engineers use it to call models from their code editors, too. Sam wants all of Cozey’s model requests to go through Gateway.

AI Gateway gives teams one interface for different model providers. If a provider is unavailable, the gateway can [route the request to another provider](https://vercel.com/docs/ai-gateway/models-and-providers/provider-options) that serves the same model. It adds no markup to provider token prices. Sam describes the added cost of routing requests through it as “basically $0 in additional overhead.”

The company is also developing what it calls the Agentic Mesh, a system to coordinate AI use across internal applications and customer experiences. The coordinating service is being built on AWS, with AI Gateway planned for model requests and Vercel for application deployment. It is intended to help teams decide which models to use and where to run applications, while giving engineering visibility into AI usage and costs.

## What's next

Sam says engineering wouldn’t have prioritized a live map of the warehouse floor. The coordinator who needed to see where the boxes were could make a different call, build the map, and share it with the people moving them. When the digital team sees an idea worth taking further, it has a working app to build on.

Cozey chose a custom storefront on Vercel so it could decide how shoppers explore its furniture. Sam’s next goal is for employees outside engineering to share that control. If shoppers keep asking the same question about a sofa, the support rep who hears it could put the answer on the product page.

[Read more](https://vercel.com/blog/how-cozey-turns-its-operators-into-software-builders-on-vercel)
