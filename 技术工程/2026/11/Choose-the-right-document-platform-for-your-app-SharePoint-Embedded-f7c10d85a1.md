---
title: "Choose the right document platform for your app: SharePoint Embedded"
source: "Microsoft for Developers"
category: "技术工程"
score: 60
published: "2026-11-24T22:00:41+08:00"
link: "https://devblogs.microsoft.com/microsoft365dev/choose-the-right-document-platform-for-your-app-sharepoint-embedded"
tags: ["SharePoint Embedded", "文档平台", "Microsoft Graph"]
---

# Choose the right document platform for your app: SharePoint Embedded

微软介绍SharePoint Embedded的定位与适用场景，帮助开发者选择文档平台架构。

[阅读原文](https://devblogs.microsoft.com/microsoft365dev/choose-the-right-document-platform-for-your-app-sharepoint-embedded)

## 内容

Choosing a document platform is an architectural decision—not simply a storage decision. [SharePoint Embedded](https://aka.ms/spe-learn?WT.mc_id=MTC-blogC-202611) is designed for applications that need Microsoft 365-grade file and document capabilities while keeping the user experience, business logic, and navigation inside the application. 

## What SharePoint Embedded is

SharePoint Embedded is a cloud-based, API-only file and document management platform built on Microsoft 365. You build an application that owns the experience; Microsoft Graph provides access to containers, files, folders, metadata, versions, search, permissions, and lifecycle operations. Content remains in the consuming organization’s Microsoft 365 tenant rather than moving into the developer’s tenant. 
It is not a SharePoint site, a document library with the navigation hidden, a SharePoint Framework solution, or generic object storage. There is no standalone end-user interface and no no-code path; SharePoint Embedded is for teams building or deploying an application. 

## A simple decision test

**Use SharePoint Embedded when documents are part of your product experience—not the destination users navigate to.** 
Here are some strong-fit scenario examples for SharePoint Embedded:  

* **Embedded document workflows:** Case management, claims, contracts, records, onboarding, project workspaces, and industry applications where files support a guided business process.

* **Multitenant SaaS:** An ISV can keep each customer’s documents in that customer’s Microsoft 365 tenant while delivering one consistent application experience.

* **Microsoft 365 collaboration inside your app:** Add Office viewing, editing, co-authoring, version history, recycle bin, permissions, and search without rebuilding mature document services.

* **Compliance-sensitive solutions:** Apply eligible Microsoft Purview capabilities—including retention, eDiscovery, audit, sensitivity labels, and data loss prevention—subject to licensing and supported configurations.

* **Enterprise AI grounding:** Ground custom agents on governed enterprise files without first copying those files into an external vector database, where the required search and retrieval capabilities are enabled, licensed, and available (some are in preview).

Learn more about the [scenarios and use cases for SharePoint Embedded](https://learn.microsoft.com/sharepoint/dev/embedded/scenarios-and-use-cases?WT.mc_id=MTC-blogC-202611). 

## When another platform is likely a better choice

SharePoint Embedded is purpose-built for application-centric document experiences, but it is not the best fit for every workload. Consider where users should work and which capabilities the application needs before choosing it. 
If users should work primarily in SharePoint or Teams, a conventional SharePoint site or library will usually be a better fit than SharePoint Embedded.  
If the application needs object storage without Microsoft 365 document, collaboration, search, or compliance capabilities, Azure Blob Storage may be a better fit than SharePoint Embedded.  

## How the architecture changes the conversation

SharePoint Embedded organizes content into **containers**, grouped by a **container type**. The container type ties an owning application to access behavior, configurable capabilities, and billing accountability. A container is the storage, security, and compliance boundary for its files and folders.  
This separation supports both enterprise line-of-business applications and multitenant SaaS. The developer tenant owns the app registration and container type; the consuming tenant hosts the containers and content. One owning application is associated with one container type, so you should deliberately make that design decision. 
Learn more about [SharePoint Embedded app and tenant architecture](https://learn.microsoft.com/sharepoint/dev/embedded/plan/app-tenant-architecture?WT.mc_id=MTC-blogC-202611), as well as [container types and containers](https://learn.microsoft.com/sharepoint/dev/embedded/plan/container-types-containers?WT.mc_id=MTC-blogC-202611).  

## Isolation without creating a governance blind spot

Because the application supplies the user experience, users typically do not navigate to a supporting SharePoint site, which helps keep them within the application's workflow rules. At the same time, tenant administrators retain governance capabilities through the SharePoint admin center and PowerShell, and authorized compliance teams can apply supported Microsoft 365 controls. 
Permissions remain central to the design. Search and retrieval must be scoped to the application’s container type or containers, and results are security trimmed for the signed-in user. Treat container boundaries, membership, sharing policy, and application permissions as part of the product architecture—not as a post-launch configuration task. 
Learn more about how to [plan authentication and permissions](https://learn.microsoft.com/sharepoint/dev/embedded/plan/authentication-permissions?WT.mc_id=MTC-blogC-202611) and [plan security, compliance, and governance](https://learn.microsoft.com/sharepoint/dev/embedded/plan/security-compliance-governance?WT.mc_id=MTC-blogC-202611) for a SharePoint Embedded application.  

## Bring governed content to Copilot and agent experiences

SharePoint Embedded content is not automatically exposed to Microsoft 365 Copilot. Discoverability is governed at the container-type level and remains under tenant control. When enabled and appropriately licensed, applications can use Microsoft Search, the Microsoft 365 Copilot Retrieval API, or a Microsoft Foundry SharePoint knowledge source (preview) to [ground agents on content](https://learn.microsoft.com/sharepoint/dev/embedded/plan/ground-ai-without-a-vector-db?WT.mc_id=MTC-blogC-202611) that remains inside the customer’s Microsoft 365 tenant. 
This is an important distinction: SharePoint Embedded can provide governed retrieval without requiring an application to maintain a separate copy of enterprise documents in an external vector database. Some search, retrieval, and agent capabilities remain in preview, so production designs should validate current availability, permissions, billing, and API versions. 
Learn how to [add Microsoft 365 Copilot and agent experiences](https://learn.microsoft.com/sharepoint/dev/embedded/build/agent-experiences?WT.mc_id=MTC-blogC-202611) and how to [ground AI on enterprise content without an external vector database](https://learn.microsoft.com/en-us/sharepoint/dev/embedded/plan/ground-ai-without-a-vector-db?WT.mc_id=MTC-blogC-202611). 

## Understand the cost model early

SharePoint Embedded is consumption based and billed through an Azure subscription. [Current billing meters](https://learn.microsoft.com/sharepoint/dev/embedded/reference/billing-meters?WT.mc_id=MTC-blogC-202611) include active storage, archived storage, application-initiated Microsoft Graph transactions, and egress. Storage measurement includes more than visible files: metadata, versions, recycle bin content, and content in the deleted-container collection can also contribute. 
Production container types support [two accountability models](https://learn.microsoft.com/sharepoint/dev/embedded/plan/choose-billing-model#billing-models?WT.mc_id=MTC-blogC-202611). With [**standard billing**](https://learn.microsoft.com/sharepoint/dev/embedded/plan/choose-billing-model#standard-billing?WT.mc_id=MTC-blogC-202611), the developer or application-owning tenant pays. With [**pass-through billing**](https://learn.microsoft.com/sharepoint/dev/embedded/plan/choose-billing-model#pass-through-billing?WT.mc_id=MTC-blogC-202611), each consuming tenant pays for its use. The billing model is selected when the container type is created and cannot be converted later; changing it requires a new container type. 
When comparing platforms, it's important to model the full workload: expected file growth, versioning, retention, Graph call volume, downloads, lifecycle state, operational administration, and the engineering cost of reproducing Microsoft 365 collaboration and compliance services elsewhere. 
Learn more about the [SharePoint Embedded billing model](https://learn.microsoft.com/sharepoint/dev/embedded/plan/choose-billing-model#billing-models) and [billing meters](https://learn.microsoft.com/sharepoint/dev/embedded/reference/billing-meters).  

## A practical planning checklist

1. Define the application experience and confirm that users should remain in the app rather than navigate to SharePoint.

1. Choose the single-tenant or multitenant architecture and identify the developer and consuming tenants.

1. Design the container boundary around security, compliance, lifecycle, scale, and business ownership.

1. Choose trial versus production and standard versus pass-through billing before creating the container type.

1. Model storage, versions, recycle-bin retention, transactions, egress, and potential archive use.

1. Plan authentication, application permissions, user roles, external sharing, and tenant administration.

1. Validate the Office, search, Purview, Copilot, and agent capabilities your scenario requires, including licensing and preview status.

1. Build observability for usage, cost, failures, throttling, and lifecycle operations before production launch.

## Turn your document strategy into action

SharePoint Embedded is most compelling when an application needs to treat documents as a native part of its product while preserving Microsoft 365 boundaries, collaboration, and governance. It gives developers control of the experience without requiring customers to move their content outside Microsoft 365. 
It is not the automatic answer for every file workload. The right choice depends on the experience you are building, the compliance capabilities you need, where the content must reside, and who should operate and pay for the service. Make that decision early—and make it as a product architecture decision, not a late-stage storage substitution. 

## Start building your app

If SharePoint Embedded is a fit for your app, you can get started by pointing your coding assistant at the [**SharePoint Embedded MCP server**](https://learn.microsoft.com/sharepoint/dev/embedded/build/sharepoint-embedded-mcp-server?WT.mc_id=MTC-blogC-202611) (preview) to provision and manage resources through natural language. Run: npx [@microsoft/spe-mcp](https://github.com/microsoft/SharePoint-Embedded-MCP-Server) and then ask it to create a SharePoint Embedded project and a sample app you can upload files to. 
Prefer to start with a guided view? Use the [**SharePoint Embedded Visual Studio Code extension**](https://marketplace.visualstudio.com/items?itemName=SharepointEmbedded.ms-sharepoint-embedded-vscode-extension) to create a container type, configure the owning app and billing, register the container type, create containers, and load a sample app.  
**If you're attending ESPC26**, add the [Modernize Legacy Systems for the Copilot Era with SharePoint Embedded session](https://espc.tech/conference/espc-2026/programme/modernize-legacy-systems-for-the-copilot-era-with-sharepoint-embedded/) on 1 Dec at 15:15 CET to your schedule. James Eccles and Shreyas Saravanan, Microsoft, will explore how SharePoint Embedded can provide a secure, scalable, API-driven content foundation for modernizing content-centric applications while keeping the user experience in your control. 
**Not sure where to start?** Visit the [SharePoint Embedded documentation hub](https://learn.microsoft.com/sharepoint/dev/embedded/sharepoint-embedded-documentation?WT.mc_id=MTC-blogC-202611) to learn more about SharePoint Embedded and [whether it fits your app](https://learn.microsoft.com/sharepoint/dev/embedded/scenarios-and-use-cases?WT.mc_id=MTC-blogC-202611). 
***Publication note:*** *Features identified as preview may change. Confirm current Microsoft Learn documentation, licensing, limits, and regional availability before production deployment.*
