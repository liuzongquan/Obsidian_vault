---
title: "New Capabilities for Building Digital Teammates in Microsoft Teams"
source: "Microsoft for Developers"
category: "技术工程"
score: 76
published: "2026-11-17T18:00:34+08:00"
link: "https://devblogs.microsoft.com/microsoft365dev/new-capabilities-for-building-digital-teammates-in-microsoft-teams"
tags: ["Teams Agent", "Agentic Users", "HTML widgets"]
---

# New Capabilities for Building Digital Teammates in Microsoft Teams

微软为Teams新增Agentic Users、线程化回复、Agent计划步骤、HTML组件和Socket模式等能力，支持构建数字队友型agent。

[阅读原文](https://devblogs.microsoft.com/microsoft365dev/new-capabilities-for-building-digital-teammates-in-microsoft-teams)

## 内容

Agents are becoming part of how people work together. In Microsoft Teams, developers can build agents that do more than respond to requests. They can participate in conversations, contribute to shared work and help people move from discussion to decision and action. As part of the broader Microsoft 365 Copilot agent ecosystem, Teams brings these digital teammates into the conversations where collaboration already happens. 
New Teams capabilities support this through agent identity, conversational context, visible progress and interactive experiences. Together, they help people explore questions, evaluate recommendations and act without leaving Teams.

## **What’s new at a glance**

Six updates improve how teams work with agents, while a seventh makes agents easier to build and test: 

* **Agentic Users** *(in public preview)*: agents that act as themselves can join the team under their own identity, with an accountable owner and administrator controls.

* **Threaded replies** *(in public preview)*: each task in a one-to-one agent chat gets its own thread, so developers can keep its context separate.

* **Agent plans and steps** *(in public preview)*: people see what the agent is doing, and when it needs them, without extra messages.

* **Streaming in group chats and channels** *(available now)*: answers appear as they’re written, in the conversations where teams work.

* **Extended Markdown** *(available now)*: tables, code and checklists, with citations, so answers are easy to scan and check.

* **HTML widgets** *(in public preview)*: interactive views inside a response, so people can explore options and act without leaving the conversation.

* **Socket mode** *(in public preview)*: developers run and test an agent in Teams without a public endpoint or tunnel.

To see these capabilities in practice, we follow a fictional manufacturing company, Caldova, and its agent, Supplier Analyst, which helps procurement teams evaluate suppliers. The team needs 24 batches but can cover only 8 internally. Supplier Analyst brings capacity information, supporting evidence and outstanding requirements into the conversation so the team can compare options and understand what remains before committing to a supplier. 

## **Bring the agent into the team**

A digital teammate needs more than a name in a chat. It needs a place on the team.  
**Give an identity to agents that act as themselves.** Agentic Users (in public preview) give these agents their own Microsoft Entra accounts, so their messages and actions show up under the agent's own name, not under a person's account or a shared app. People can find an agent by name, add it to chats, channels and meetings, and @mention it like a colleague in Teams and across Microsoft 365 apps. Its profile identifies its owner, and its actions are attributed to the agent in audit logs. Not every agent needs its own identity: application-style agents and personal assistants may use different identity models.
[caption id="attachment\_26460" align="aligncenter" width="226"][![Image of an agent in the org chart](https://devblogs.microsoft.com/microsoft365dev/wp-content/uploads/sites/73/2026/11/Supplieranalyst_LPC-1-226x300.webp)](https://devblogs.microsoft.com/microsoft365dev/wp-content/uploads/sites/73/2026/11/Supplieranalyst_LPC-1.webp) *Supplier Analyst’s profile identifies it as an AI agent and shows its contact details and reporting relationship*.[/caption]
**Enable proactive contributions.** With its own identity and scoped access, an agent can contribute without waiting to be asked, within limits the organization sets. It can post an update, follow up on an open question or nudge work that has stalled. 
**Keep administrators in control.** That independence comes with oversight. Administrators approve the agent, define what it can access, review its activity in Microsoft Agent 365 down to individual tool calls, and disable it when needed.  
**Build on the Teams SDK.** Developers use the SDK they already know, with existing cards, reactions and API calls carrying over. On platforms that create many agents, each acting as itself, developers can maintain one Teams app while people work with distinct digital teammates. To implement this pattern, follow the [build an agent factory](https://learn.microsoft.com/en-us/microsoftteams/platform/concepts/agentic-identity/agent-factory/build-agent-factory) guide.  
In our example, people find Supplier Analyst by name, add it to the capacity-planning conversation and @mention it like another colleague. They can also message it directly with a follow-up question. 

## **Keep the right conversation in context**

**Organize ongoing work into separate threads.** Threads keep related exchanges together, helping people return to a topic without mixing unrelated discussions. [Threaded replies](https://learn.microsoft.com/en-us/microsoftteams/platform/bots/how-to/conversations/agent-chat-threads) *(in public preview)* bring this organization to one-to-one agent conversations. Developers can use threads as task or session boundaries and choose which conversation history to bring into each follow-up.

## **Make the agent’s work visible and useful**

**Show progress without filling the chat.** With [agent plans and steps](https://learn.microsoft.com/microsoftteams/platform/agents-in-teams/integrate-ai/agent-plans) *(in public preview)*, developers can show progress on multistep tasks, completed work and requests for input without filling the conversation with extra messages. Completed steps remain available for review alongside the final response.
**Stream responses as they’re generated.** With [streaming in group chats and channels](https://learn.microsoft.com/en-us/microsoftteams/platform/bots/streaming-ux) *(available now)*, people can see an agent's response unfold in real time rather than waiting for the entire answer. This makes interactions feel more responsive, especially when generating longer responses. 
**Present information clearly.** [Extended Markdown](https://learn.microsoft.com/en-us/microsoftteams/platform/bots/how-to/format-your-bot-messages#extended-markdown-mode) *(available now)* brings richer formatting to Teams messages, giving developers more ways to organize and present information—from comparison tables to syntax-highlighted code and scannable checklists—even as content streams into the conversation. Citations help readers verify the information presented.  
**Make the conversation interactive.** [HTML widgets](https://learn.microsoft.com/en-us/microsoftteams/platform/html-widgets/send-html-widgets) *(in public preview)*embed custom interactive views in an agent's response. Developers can connect them to business logic and MCP tools, so people can explore options and act in the conversation instead of switching apps.
Watch the Supplier Analyst agent explain its recommendation, show its progress and bring an interactive capacity view into the Teams conversation. 
[video width="1528" height="1080" mp4="https://devblogs.microsoft.com/microsoft365dev/wp-content/uploads/sites/73/2026/11/plan.html\_.thread\_zoomedit.2.mp4" autoplay="true"][/video]
In the demo, a team member asks Supplier Analyst to explain its supplier recommendation. The agent shows its progress as it reviews capacity, compares suppliers and checks quality requirements and continuity obligations. 
In a thread, Supplier Analyst recommends shortlisting Aster, with conditions: Aster’s indicated capacity of 16 external batches could cover the shortfall, while Meridian’s 12 would leave four batches uncovered. Citations connect the recommendation to supporting evidence, with unresolved requirements clearly flagged. 
At the team’s request, Supplier Analyst adds an HTML widget to the thread. A larger canvas presents next steps, including named owners for outstanding reviews. Adjusting external capacity assumptions immediately changes the displayed coverage and remaining gap. The decision to commit remains with the team. 
Keeping the conversation, supporting evidence and interactive tools together helps people move from discussion toward a decision, with clear owners for the remaining actions and no need to switch apps. 

## **Build and test the experience**

**Get your agent into Teams faster.** [Socket mode](https://learn.microsoft.com/en-us/microsoftteams/platform/agents-in-teams/agent-connectivity) *(in public preview)* lets developers run and test an agent in Teams without setting up a public HTTPS messaging endpoint or development tunnel. This simplifies testing in a real Teams conversation while building locally. During public preview, socket mode supports newly created agents for development and testing only; production agents still require an HTTPS messaging endpoint. 

## **Go deeper at Ignite**

See how these capabilities come together to create collaborative agents in Teams. Join us at Ignite to explore what's possible, then get hands-on with a working example. 
**BRK209 | Beyond the Agent: Building Digital Teammates and Agentic Workflows in Microsoft Teams** 
Explore how agent identity, conversational context, visible progress and interactive interfaces fit together in collaborative workflows. See how to design agents that contribute to shared work while keeping people in control. [View the breakout session.](https://ignite.microsoft.com/en-US/sessions/1787856604700001Ewpl-1791588244804001Cz5v?source=sessions) 
**LAB651 | Build AI Agents in Teams** 
Put the concepts into practice with the Teams SDK. In this hands-on lab, you’ll run and explore Supplier Analyst, the same example used in this post, and learn how its interactions work in Teams. The lab runs four times during Ignite. [Choose a lab time](https://ignite.microsoft.com/en-US/sessions?filter=&search=lab651&sortBy=relevance).

## **Ready to get started?**

Head to [Teams.dev](https://developer.microsoft.com/en-us/microsoft-teams) to build your first agent, and check the [developer release announcements](https://learn.microsoft.com/en-us/microsoftteams/platform/developer-announcements) for the latest capabilities and preview updates.
