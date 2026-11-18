---
title: "Introducing the Starter Pack for Work IQ"
source: "Microsoft for Developers"
category: "技术工程"
score: 75
published: "2026-11-18T07:15:21+08:00"
link: "https://devblogs.microsoft.com/microsoft365dev/introducing-the-starter-pack-for-work-iq"
tags: ["Work IQ", "Starter Pack", "演示数据"]
---

# Introducing the Starter Pack for Work IQ

微软开源Work IQ Starter Pack，用脚本为演示租户生成虚构用户与业务数据，便于快速试用Copilot与Work IQ。

[阅读原文](https://devblogs.microsoft.com/microsoft365dev/introducing-the-starter-pack-for-work-iq)

## 内容

## Announcing the Starter Pack for Work IQ

Anyone who has prepared a Copilot demo or who wanted to play with Copilot and Work IQ without touching real business data knows the hardest part is the lack of demo/test content in the target tenant: no emails worth summarizing, no meetings to recap, no documents or business records for an agent to reason over. Today we are excited to announce the launch of the [Starter Pack for Work IQ](https://github.com/microsoft/Work-IQ-Starter-Pack), a new open source project that fills a demo or developer tenant with a consistent, realistic and fully fictitious set of users, content and business data, so you can start exploring Work IQ in minutes rather than days.
**Watch the video: "Introducing the Starter Pack for Work IQ"**See the Starter Pack for Work IQ in action.

## Understanding what the Starter Pack for Work IQ is

The Starter Pack for Work IQ is a collection of PowerShell scripts that automates the provisioning of demo users, content and business data onto a target demo or developer tenant. It gives you a consolidated knowledge base for exploring and experimenting with Work IQ, and for delivering consistent demos across events, customers and teams.
All the content is built around Caldova Pharmaceuticals, a fictitious company used by Microsoft as a demo company. The pack provisions Caldova's world across Exchange Online, SharePoint Online and Microsoft Teams, as well as Dynamics 365 Sales, Customer Service and Finance and Operations. The result is a single, coherent story in which emails, Teams discussions, documents, meeting transcripts and business records all refer to the same products, suppliers, customers and people.
At the heart of the story are five demo users, each covering a role in the scenario:

|  |  |  |
| --- | --- | --- |
| **Role** | **User** | **Title** |
| Marketing | Serena Ribeiro | Market Research Analyst |
| Finance | Babak Shammas | Financial Reconciliation Lead |
| Security/Governance | Cassandra Dunn | Compliance Manager |
| Finance | Charlotte Waltson | VP Procurement |
| Sales | David Power | Sales Director |

If you prefer, you can map these five roles onto your own existing users instead: the installer looks them up in Microsoft Entra ID and replaces the demo names and email addresses in the content with theirs.
Here is an example of a fictitious email thread delivered to the demo users' mailboxes, in which the team discusses whether to bring forward the launch date of ALLER, one of Caldova's products.
[![screenshot emails image](https://devblogs.microsoft.com/microsoft365dev/wp-content/uploads/sites/73/2026/11/screenshot-emails-300x154.webp)](https://devblogs.microsoft.com/microsoft365dev/wp-content/uploads/sites/73/2026/11/screenshot-emails-scaled.webp)
The project also ships four hands-on labs that use this data to show what Work IQ can do across Copilot Chat, Copilot Cowork and Copilot Studio. More on those below.

### What gets provisioned, and your options

The pack has one installer and one cleanup script, and both handle Microsoft 365 and Dynamics 365 content. When you run the installer, you choose which content packs to deploy: Microsoft 365 content, Dynamics 365 Sales and Customer Service content, Dynamics 365 Finance and Operations content, or any combination of them. At least one pack must be selected, and the Dynamics packs can be installed even without the Microsoft 365 content.
With the Microsoft 365 content pack, the installer uses PnP PowerShell and Microsoft Graph to provision teams and channels in Microsoft Teams with actual chats and meeting transcripts, e-mails in the users' mailbox, files and lists of items in SharePoint Online.
[![screenshot teams chat image](https://devblogs.microsoft.com/microsoft365dev/wp-content/uploads/sites/73/2026/11/screenshot-teams-chat-300x149.webp)](https://devblogs.microsoft.com/microsoft365dev/wp-content/uploads/sites/73/2026/11/screenshot-teams-chat.webp)
The Dynamics 365 Sales and Customer Service pack installs the Caldova Field Engagement managed solution and creates leads, accounts, contacts, price lists, products, opportunities, quotes, orders, invoices, cases, emails and field engagements in Dataverse, together with a custom Power App. Optionally, it can also deploy SharePoint documents connected to the Dynamics 365 account records.
The Finance and Operations pack creates demo customers, released products and sales orders in an existing Finance and Operations environment, and can be selected independently of the other packs.
[![screenshot fo products image](https://devblogs.microsoft.com/microsoft365dev/wp-content/uploads/sites/73/2026/11/screenshot-fo-products-300x154.webp)](https://devblogs.microsoft.com/microsoft365dev/wp-content/uploads/sites/73/2026/11/screenshot-fo-products-scaled.webp)

## Four hands-on labs to get you started

Provisioned data is only the beginning. The Starter Pack for Work IQ includes four independent labs that show how Work IQ connects organizational knowledge, agent collaboration, enterprise actions and business data. Each lab includes a scenario, prerequisites, guided exercises and evidence checks, and you can start with any of them.

### **Lab 1: Navigating organizational intelligence**

Serena Riberio prepares a launch-readiness brief for ALLER. Using Microsoft 365 Copilot Chat and a supplied prompt, you produce a source-backed brief that pulls together emails, Teams discussions, documents and meeting transcripts. No custom agent is required, and the lab takes around 15 to 20 minutes. 

### **Lab 2: Intelligent investigation**

Babak Shammas investigates a disputed supplier invoice line for Cassandra Dunn to review. In Copilot Studio you build an orchestrator agent that retrieves evidence through the Work IQ MCP server and coordinates two published, connected specialist agents to produce a draft escalation packet. Allow 90 to 120 minutes. 

### **Lab 3: From insight to action**

Charlotte Waltson arranges a supplier-capacity review. In Copilot Cowork you create a custom skill that researches suppliers and creates the review meeting once you confirm it, turning insight into action. The lab takes about 60 to 75 minutes. 

### **Lab 4: A unified view of business data**

David Power prepares a 360-degree view of Meridian Health Alliance, a customer account. You build a read-only agent in Copilot Studio that combines Sales, Customer Service, Field Engagement and Microsoft 365 context, plus Finance and Operations data when available, using Work IQ Business apps (preview). Allow 60 to 90 minutes. 
Labs 1 to 3 only need the Microsoft 365 content pack. Lab 4 also needs the Dynamics 365 content, and the Finance and Operations pack for its F&O portion. 

## Important: demo and developer tenants only

 The Starter Pack for Work IQ is designed exclusively for demo and developer tenants. **Do not use it in a production tenant.**
The installer creates users, teams and SharePoint sites, writes emails directly into users' mailboxes, imports chat messages into Teams channels, uploads documents, and can write business data into Dynamics 365. It requires a Global Administrator account and assigns Office and Copilot licenses to the demo users. None of this belongs in a tenant where real people do real work. 
Every person, organization, product, document, communication and business record in the pack is fictitious. The content does not represent real business activity and must not be used to make medical, financial, regulatory or commercial decisions. 

## Try it, share your feedback, and meet us at Microsoft Ignite

The Starter Pack for Work IQ is ready for you today. Spin up a demo or developer tenant, run the installer, pick the content packs you need, and work through the labs. Then go further: try your own prompts, explore new scenarios and build demos tailored to your audience on top of the Caldova Pharmaceuticals data. 
This is an open source project, and it gets better with your input. Try it, tell us what works and what does not, open issues, and share your ideas and contributions on GitHub at <https://github.com/microsoft/Work-IQ-Starter-Pack>.
Happy demoing!
