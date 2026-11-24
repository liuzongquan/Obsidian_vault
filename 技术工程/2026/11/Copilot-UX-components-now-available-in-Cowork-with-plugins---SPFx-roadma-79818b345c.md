---
title: "Copilot UX components now available in Cowork with plugins - SPFx roadmap update for November 2026"
source: "Microsoft for Developers"
category: "技术工程"
score: 75
published: "2026-11-24T19:21:11+08:00"
link: "https://devblogs.microsoft.com/microsoft365dev/copilot-ux-components-now-available-in-cowork-with-plugins-spfx-roadmap-update-for-november-2026"
tags: ["Copilot UX", "SPFx 1.24", "插件"]
---

# Copilot UX components now available in Cowork with plugins - SPFx roadmap update for November 2026

Copilot UX组件现已通过插件形式支持Copilot Cowork，并预告SPFx 1.25单页应用。

[阅读原文](https://devblogs.microsoft.com/microsoft365dev/copilot-ux-components-now-available-in-cowork-with-plugins-spfx-roadmap-update-for-november-2026)

## 内容

A month ago, on October 28, Copilot UX components became [generally available (GA) with SPFx 1.24](https://devblogs.microsoft.com/microsoft365dev/copilot-ux-components-are-generally-available-bring-interactive-experiences-into-copilot/). Thank you to everyone who tried the samples, filed issues, joined the [community calls](https://aka.ms/community/calls) and shared feedback during the preview and since GA. Your input shaped that release, and it keeps shaping everything that comes next. 
This month, we have big news: **Copilot UX components are now supported and available in Copilot Cowork, packaged as plugins!** With plugins, your components light up for employees in standard Copilot chat and in Cowork, based on what they ask, without anyone having to find and open a specific agent first. And because plugins are governed with the same admin tools as other Microsoft 365 apps, IT stays in control of who gets what. 
Here's what's in this update: 

* Copilot UX components in Cowork with plugins: now supported and available, with a demo video
* A teaser of **single page apps in SharePoint**, a new UX model planned for preview in SPFx 1.25
* Quick links to this month's other SPFx news: Copilot UX components GA, SPFx 1.24.2, the SPFx Dev Skills test results and the [developer survey](https://aka.ms/spfx/feedback), open until December 2
* The updated SPFx roadmap

As always, this is a community-driven journey. Every GitHub issue, community call question, sample and survey answer helps us decide where to go next. 

## **Now available: Copilot UX components in Cowork with plugins**

In our [September update](https://devblogs.microsoft.com/microsoft365dev/sharepoint-framework-spfx-roadmap-update-september-2026/), we listed Cowork among the places where we want Copilot UX components to meet your users. We're thrilled to share that this is now supported and available! 
At GA, a declarative agent and its Copilot UX components ship together in one SPFx solution. People open the agent, and the components render in the conversation. That works well when people know which agent to use, but most people simply ask Copilot for what they need. 
With plugin support, you package your Copilot UX components as a plugin, together with your skills and other assets. Once the plugin is deployed and activated in the context, Copilot detects the user's intent and brings in the right component, directly in standard Copilot chat and in Cowork. There's no agent to switch to and nothing for the user to activate. The capabilities simply light up for the people who have the plugin.
[embed]https://www.youtube.com/watch?v=EJskzYACUsA[/embed]

### **What you'll see in the video**

The demo starts in a normal Copilot chat, not scoped to any agent. A company plugin is deployed to every employee, centrally from the admin center, so the components are simply there when the intent matches: 

* Ask "What should I focus on today?" and, instead of a wall of text and links, get a personal dashboard connected to back-end systems, with learning, priority emails and a jump straight into Outlook.
* Ask for the vacation requests waiting for your decision and approve them right in the conversation, without switching to another tool.
* See how the company stock is performing in an interactive chart, from the past week to the past year.
* Ask what's for lunch in Helsinki and the component picks up the location from your prompt. Compare it with the menu in Singapore while you're at it.
* Say you want to praise Johanna for great work and get a recognition component with Johanna already selected. Typing is optional: voice works too.
* Ask for a room for four at 14:00 and get a booking component with the time, date, headcount and your office (from your profile) already filled in. Pick a room, review and confirm.
* Go big with full screen mode, like a polished portal experience directly inside Copilot.

While a component loads in Cowork, the side panel shows which plugin was automatically detected and used for the request. AI understands the intent, and your component adapts to the details in the prompt, like a location, a person or a time. 
**These are fully functioning React and JavaScript components**, not limited to what a card can show, so you decide what each experience can do. The video focuses on classic intranet scenarios, but the same model works for an innovation hub, an employee agent, IT concierge support, HR, travel, expenses or any business process you want to bring into Copilot. 

### **Central control with the admin tools you already use**

For enterprises, this is the part that matters most. Plugins use the same Microsoft 365 app package format as Teams apps, Copilot agents and Office add-ins, and you manage them with the same admin tools. In the Microsoft 365 admin center, under Agents > Tools, admins decide centrally which plugins are available to which employees: 

* Deploy a plugin to the entire organization, or to specific users and groups. Deployed plugins are acquired automatically, so employees don't need to find or install anything.
* Make a plugin available to all users, or only to the users and security groups you choose.
* Block a plugin so no one in the tenant can use it.

That's exactly the setup in the video: the plugin is deployed once, centrally, for every employee, and Copilot does the rest based on intent. See [Manage plugins for Copilot Cowork](https://learn.microsoft.com/en-us/copilot/cowork/cowork-manage-plugins) for the details. 
Your components are still built with SPFx and hosted in your own Microsoft 365 tenant. Plugins change how they're packaged and how they reach your users. For a refresher on the model, see the [GA announcement](https://devblogs.microsoft.com/microsoft365dev/copilot-ux-components-are-generally-available-bring-interactive-experiences-into-copilot/).

### **How to get started**

You can start building today. At the moment, you build the plugin package manually, and the documentation walks you through each step. We're looking into providing build settings for this with SPFx 1.25, so plugins become a packaging option for your Copilot UX components. As with Copilot UX components in general, users need a Microsoft Copilot license. 
**Read the documentation: [Manually package a Copilot UX component as a plug-in](https://learn.microsoft.com/en-us/sharepoint/dev/spfx/copilot/package-copilot-ux-component-as-plugin).**
You can find the sample solution shown in the video from the [Copilot UX Component sample gallery](https://pnp.github.io/spfx-copilot-components/samples/zava-one-hub/). This sample also includes a [sample plugin](https://github.com/pnp/spfx-copilot-components/tree/main/samples/zava-one-hub/zava-one-hub-plugin) configuration in GitHub.

## **Coming next: single page apps in SharePoint**

[![spfx single page apps image](https://devblogs.microsoft.com/microsoft365dev/wp-content/uploads/sites/73/2026/11/spfx-single-page-apps-1024x577.webp)](https://devblogs.microsoft.com/microsoft365dev/wp-content/uploads/sites/73/2026/11/spfx-single-page-apps.webp)
Here's a teaser of the next big thing: a new single page app (SPA) model for SharePoint. Today, SPFx web parts live inside the sections of a SharePoint page. With single page apps, your **SPFx solution controls the full welcome page of the site**, so you own the whole canvas, not just a zone on it. 
This is a new UX model for SharePoint, and it **unlocks unlimited UX opportunities**: small apps, line-of-business apps, immersive portals, intranet home experiences and anything else you can build for the web, built with SPFx and the skills you already have. 
And it doesn't stop at SharePoint. You can expose the same experiences in Microsoft Teams, or use Copilot UX components to bring them into Microsoft Copilot in full screen mode. This of course works with both desktop and mobile experiences. **Build once, and meet people wherever they work**.

### **Why we're excited about this model**

**You focus on the UX, and SPFx delivers it.** Implement whatever experience you need. SPFx is the delivery mechanism that gets it hosted easily and securely in your tenant, with no servers to run and no separate hosting to set up, secure or maintain. 
**Built on industry standards, with no proprietary tech.** Single page apps use standard web technologies and the frameworks and libraries you already know, so every web developer can easily create great experiences. 
**Use natural language with any agentic engine.** Describe the experience you want and let the agent and models of your choice build it as a real pro-code solution, or write the code yourself. You're not tied to any specific tool, and either way you get the same easy, secure hosting in your tenant. 
And because single page apps are built with SPFx and run in SharePoint, you also get: 

* **SharePoint as your storage model.** Store your app's data in SharePoint lists and libraries, with permissions, versioning, search and your Microsoft Purview policies already in place.
* **The same API access as any SPFx solution.** Call Microsoft Graph and SharePoint APIs, or bring in data from anywhere else: a Microsoft Entra ID secured web API, Azure Functions, Dataverse or your own database behind an API.
* **Authentication, security and compliance included.** SharePoint takes care of sign-in and security, and your app runs inside your Microsoft 365 tenant's compliance boundary.
* **Delegated permissions.** Your app works on behalf of the signed-in user, so people only see and do what they already have access to. Initially, single page apps share the same API permissions and scopes as your other SPFx solutions, and we're also looking into supporting unique Entra ID app registrations for your solutions.
* **Admin governance built in.** Admins stay in control of what's deployed in the tenant and which APIs it can access.
* **The SharePoint site is still there.** People land in your app when they open the site, and the site keeps all its other features: document libraries, lists, permissions, sharing, search and more.

We're planning a preview with SPFx 1.25 and general availability with SPFx 1.26. We'll share more details, samples and documentation as we get closer to the preview. We can't wait to see what you build with this model! 
[![spfx nov roadmap blog post graphics image](https://devblogs.microsoft.com/microsoft365dev/wp-content/uploads/sites/73/2026/11/spfx-nov-roadmap-blog-post-graphics-1024x577.webp)](https://devblogs.microsoft.com/microsoft365dev/wp-content/uploads/sites/73/2026/11/spfx-nov-roadmap-blog-post-graphics.webp)

## **More SPFx news this month**

### **Copilot UX components are generally available**

On October 28, we shipped SPFx 1.24 and Copilot UX components became generally available, together with React 18 and Node.js 24 and 26 support. If you missed it, read the [GA announcement](https://devblogs.microsoft.com/microsoft365dev/copilot-ux-components-are-generally-available-bring-interactive-experiences-into-copilot/) for licensing, supported clients and how to get started. 

### **SPFx 1.24.2: React 18 dependency fixes**

SPFx 1.24.2 shipped on November 20. It's a small maintenance release that fixes two React 18 dependency issues: an npm installation conflict caused by the image helper, and TypeScript build failures with pnpm. If you ran into either one, the [SPFx 1.24.2 release notes](https://learn.microsoft.com/en-us/sharepoint/dev/spfx/release-1.24.2) have the upgrade steps. Thank you to everyone who reported these in the [SPFx issue list](https://aka.ms/spfx/issues). 

### **SPFx Dev Skills v1.1.2, tested across agents and models**

SPFx Dev Skills v1.1.2 brings the skill up to date with SPFx 1.24.1, including migrating existing projects to React 18. We also measured how much it helps: across 105 evaluation runs with 7 agent and model combinations, the updated skill improved upgrade quality for every one of them. Read the full results, including why the biggest model isn't always the one you need, in "[SPFx Dev Skills for SPFx 1.24.1: tested across agents and models](https://devblogs.microsoft.com/microsoft365dev/spfx-dev-skills-for-spfx-1-24-1-tested-across-agents-and-models/)", and get the skill from the [SPFx Dev Skills repository](https://github.com/SharePoint/spfx-dev-skills). Thank you, [Waldek Mastykarz](https://www.linkedin.com/in/waldekmastykarz/), and everyone who has tried the skill and shared feedback. 

### **Last call: the SPFx developer survey closes December 2**

The SPFx developer survey is open until Wednesday, December 2, 2026. If you haven't answered yet, please take a few minutes to tell us how SPFx is working for you and what you need next. Your answers help us decide where to invest. Read more in "[Your voice shapes SPFx: take our developer survey](https://devblogs.microsoft.com/microsoft365dev/your-voice-shapes-spfx-take-our-developer-survey/)". 

* **Take the survey: <https://aka.ms/spfx/feedback>**

Thank you to everyone who has already shared their feedback! 🙏

## **Roadmap**

We continue to evolve towards a more predictable, quarterly-oriented release cycle, and we keep the public SPFx roadmap on Microsoft Learn (https://learn.microsoft.com/en-us/sharepoint/dev/spfx/roadmap) up to date as plans firm up. Here's the current set of investments for upcoming SPFx releases. 

**Version 1.24: October 28, 2026 (shipped)** 

* Copilot UX components general availability
* React 18 (18.3.1) for React-based SPFx solutions
* Node.js 24 and Node.js 26 support, alongside Node.js 22
* SharePoint Store distribution for solutions with Copilot UX components
* Build-time declarative agent validation, display mode improvements and dynamic tool discovery
* Addressing npm audit findings

**Version 1.24.1: November 2, 2026 (shipped)** 

* Default project scaffolding references stable SPFx packages instead of release candidate packages
* Addressing reported npm dependency vulnerabilities

**Version 1.24.2: November 20, 2026 (shipped)** 

* React 18 dependency fixes for the image helper and SPFx runtime packages

**Version 1.25: December 2026 / January 2027 (planned)** 

* Exploring build settings to package Copilot UX components and skills as plugins, replacing today's manual packaging
* Single page app (SPA) model for SharePoint, preview
* [SPFx CLI](https://github.com/sharepoint/spfx) general availability, with updated open-source templates and a planned transition from the Yeoman generator
* Dependency maintenance and quality improvements, including addressing any new npm audit findings
* Other potential areas based on customer and partner feedback

**Version 1.26 (planned)** 

* Continue evolving the Copilot UX component experiences with new features
* Single page app (SPA) model for SharePoint, general availability
* Dependency maintenance and quality improvements, including addressing any new npm audit findings
* Other potential areas based on customer and partner feedback

Further out, we're exploring navigation customizers and SPFx-powered views in lists for future releases, with no target release yet. 
Roadmap items represent our current plans and may change as development progresses and customer feedback is incorporated. We'll keep you posted through these monthly updates.
[![spfx nov roadmap blog post roadmap image](https://devblogs.microsoft.com/microsoft365dev/wp-content/uploads/sites/73/2026/11/spfx-nov-roadmap-blog-post-roadmap-1024x577.webp)](https://devblogs.microsoft.com/microsoft365dev/wp-content/uploads/sites/73/2026/11/spfx-nov-roadmap-blog-post-roadmap.webp)

## **Top of mind**

These are the items that are top of mind for us, and which we want to address as soon as possible: 

* Mobile support for Copilot UX components on Android and iOS, including Teams mobile is gradually now rolling out to production - changes are already completed and will be soon available for customers worldwide
* Automatic Sync to Teams for solutions that combine Copilot UX components with SPFx Teams functionality, also planned as a fast follow. Until then, use a manually created Teams package for these solutions.
* More Copilot surfaces for Copilot UX components, building on the new Cowork support through plugins.
* Sharing what we heard in the SPFx developer survey.

We encourage you to **keep sharing feedback** to support our planning for the upcoming quarters. We already have an extensive list of ideas and enhancements in mind, and we're always interested in your input. 

## **What's next?**

SPFx is the pro-code way to extend Microsoft 365 and build experiences for Microsoft Copilot, SharePoint, Microsoft Teams, Viva Connections and Outlook. With Copilot UX components now available in Cowork and single page apps on the way, **there has never been more room to build with your favourite tooling** - with automatic hosting and other benefits you get from Microsoft 365 side. 
If you're building experiences for Copilot, Microsoft 365 and Power Platform, join our [community calls](https://aka.ms/community/calls). They run every week, with live demos, product updates and time for your questions. Bring your own demos too: we'd love to see what you're building with SPFx and Copilot UX components. You'll find call details and community assets at <https://aka.ms/community/home>. 
You can find all monthly SPFx roadmap updates on the [Microsoft 365 Developer Blog](https://devblogs.microsoft.com/microsoft365dev). Follow us on [LinkedIn](https://www.linkedin.com/showcase/microsoft365dev) and [X](https://x.com/microsoft365dev) to stay up to date, and if you have feedback or input on this post, leave a comment and we'll get back to you. 
Finally, a **huge thank you to our community**: the MVPs, partners, customers, community call presenters, sample contributors and everyone who files issues, answers surveys and helps others along the way. You shape SPFx every single month. Let's keep building great things together. 
We'll be back with the next roadmap update in December. 
~~Happy coding!~~ Happy building! Sharing is caring! 🧡
