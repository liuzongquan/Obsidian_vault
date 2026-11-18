---
title: "Frontier Tuning opens to more customers, with new tools for your teams"
source: "Microsoft for Developers"
category: "技术工程"
score: 82
published: "2026-11-19T00:00:06+08:00"
link: "https://devblogs.microsoft.com/microsoft365dev/frontier-tuning-opens-to-more-customers-with-new-tools-for-your-teams"
tags: ["Frontier Tuning", "模型微调", "私有预览"]
---

# Frontier Tuning opens to more customers, with new tools for your teams

微软扩大Frontier Tuning私有预览，新增GitHub Copilot调优插件、CLI/API与发布到Cowork，可选GPT 6 Luna与MAI Code 2 Flash。

[阅读原文](https://devblogs.microsoft.com/microsoft365dev/frontier-tuning-opens-to-more-customers-with-new-tools-for-your-teams)

## 内容

In June at Microsoft Build, we introduced Frontier Tuning and opened a private preview with a focused group of customers. The idea is to help AI work the way your business does, using your own expertise as the standard it's measured against. 
Since then, private preview customers have been building and testing tuned agents for work that matters to their business, and the product has grown with them. Today at Microsoft Ignite, we're sharing three updates: new tools that let your own teams tune, a look at how EY is putting Frontier Tuning to work, and an expanded private preview so more organizations can get started.

[cta-button text="Sign up for the private preview" url="https://aka.ms/FrontierTuning" color="btn-primary" align="center"] 

### **Frontier Tuning expands private preview, putting tuning in the hands of your makers and experts.**

At launch, private preview customers worked closely with our Forward Deployed Engineers to define scenarios, set evaluation criteria and run tuning. What we learned from that work shaped the tools private preview customers can use starting today: 

* **The Frontier Tuning plugin for GitHub Copilot** helps makers and subject-matter experts build a Tuning Environment together, drawing on how your work gets done through Work IQ.

* **The Frontier Tuning CLI and APIs** let developers run tuning from the tools they already use and build tuned skills into their own agents.

* **Publishing to Cowork as a plugin** puts your experts' judgment in user's hands once your makers sign off. And when users hit a case worth learning from, they can send it back to your Tuning Environment.

* **Model choice**, with GPT 6 Luna and MAI Code 2 Flash available for tuning in the private preview.

Your teams set the standard, run the work, and decide what moves to production. 
Tuning is also coming to Microsoft Copilot Studio in the near future, so makers can evaluate and tune skills using a similar approach described here. We'll share more as availability gets closer.

### **See the difference before it ships**

A Tuning Environment holds four things: task, rubrics that describe good work in your experts' terms, samples for training and evaluation, and the tools your skill uses in production. That separation means you're measuring how a tuned version handles cases it wasn't trained on. 
[![Picture1 image](https://devblogs.microsoft.com/microsoft365dev/wp-content/uploads/sites/73/2026/11/Picture1-1-300x108.webp)](https://devblogs.microsoft.com/microsoft365dev/wp-content/uploads/sites/73/2026/11/Picture1-1.webp)
Tuning runs in rounds, a process called hill climbing. Each round produces a new version, grades it against your rubrics on the evaluation samples, and builds on what improves. Your makers review the results and choose which version, if any, goes to users. The Microsoft 365 Frontier Tuning service manages your samples, tools, rubrics and tuned models, with secure storage and access controls. 
How far you climb depends on how rich your Tuning Environment is: rubrics that capture what good looks like to your experts, samples that reflect real cases, and the same tools and knowledge your skill uses in production. 
You also choose what to tune. Many teams start by improving the skill itself, which keeps you flexible as you work across supported models. When you need more, model tuning brings your expertise into a model your organization manages. 

### **Customer spotlight: EY**

Private preview customers are applying Frontier Tuning to specialized work where their own standards define quality. 
For example, **EY** is tuning its Tax Advisor agent to help its tax professionals research more effectively, with EY’s professionals continuing to own the advice they give clients. EY's tax experts encoded their methodology, voice and review standards as rubrics, and connected the Tuning Environment to the same precedent search the agent uses in production.
*"EY's tax methodology and review standards are what make our advice trustworthy. Encoding them as rubrics let a small model learn to research, cite and hedge the way our professionals do, and on our own quality bar it now outperforms a frontier model."*   
***Benjamin Ambrosino****, EY Global Tax Chief Technology Officer*

### **Keep improving after launch**

Work changes, and a tuned skill should keep up. Users in Cowork can choose to share examples from their own work back to your Tuning Environment. When requirements change or you want to try a different model, your team can refresh samples, update rubrics and run another round, using the same evaluation to compare the new version with the one in use today. 

### **Join the expanded private preview**

We're opening the private preview to more customers in the Frontier program. If you have specialized work, experts who know what good looks like, and a standard AI needs to meet before you'll rely on it, we'd like to hear from you. 
There's no charge for Frontier Tuning during the private preview. Pricing details will be shared before it becomes more broadly available. 
**Sign up for the private preview at** [**aka.ms/FrontierTuning**](https://aka.ms/frontiertuning)
