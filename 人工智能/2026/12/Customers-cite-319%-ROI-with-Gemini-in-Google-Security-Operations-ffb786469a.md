---
title: "Customers cite 319% ROI with Gemini in Google Security Operations"
source: "Google Cloud Blog"
category: "人工智能"
score: 73
published: "2026-12-02T01:00:00+08:00"
link: "https://cloud.google.com/blog/products/identity-security/customers-cite-319-percent-roi-with-gemini-in-google-security-operations/"
tags: ["Gemini SecOps", "IDC报告", "SOC自动化"]
---

# Customers cite 319% ROI with Gemini in Google Security Operations

Google 引用 IDC 与 Omdia 报告，称 Gemini 在安全运营中带来 319% 三年 ROI 并减少 5.9 个 FTE 招聘。

[阅读原文](https://cloud.google.com/blog/products/identity-security/customers-cite-319-percent-roi-with-gemini-in-google-security-operations/)

## 内容

The most time-consuming part of a security investigation usually happens before anyone makes a decision. Analysts look up indicators, jump between the SIEM, EDR, and cloud consoles to piece together what happened, and then write a final report once the case closes. This work falls on teams that are already stretched thin. 

Two new reports look at what happens when Gemini in Google Security Operations automates that manual legwork inside the SOC — enriching alerts, summarizing cases, and running autonomous tasks to give stretched teams their time back. [IDC interviewed senior leaders](https://cloud.google.com/resources/content/idc-business-value-google-secops-gemini-report) about the business impact of using Gemini in Security Operations features, and [Omdia tested three Google Security Operations agents](https://cloud.google.com/resources/content/omdia-agentic-defense-google-secops) for a technical first look.

### The business case for agentic SOC automation

IDC spoke with organizations across seven industries, from midmarket companies to global enterprises. Despite their differences, they reported Gemini delivering significant business impact and team efficiencies.

![image 1](https://storage.googleapis.com/gweb-cloudblog-publish/images/image_1_dc4xOo5.max-1000x1000.png)

Figure 1: Financial and operational results IDC measured across the organizations in its study.

IDC partially attributes a material amount of the 319% three-year return on investment to avoiding business disruption: Estimated time to address impactful incidents was cut in half, translating to less revenue lost due to downtime and recovery. 

The rest of the return comes from helping employees be more efficient, and retiring redundant tools. "Alongside this released capacity, the interviewed organizations quantified hiring they have been able to defer as their estates grew: 5.9 FTEs avoided, worth $587,500 annually," IDC said. 

Gemini changes how work gets done, and for many security professionals it starts the moment an analyst opens a case.

### Agent-empowered investigation workflow

Previously, when a raw alert arrived the analyst would build context on it by manually stitching information together across several tools. With Gemini in Google Security Operations, the alert arrives already enriched and triaged, Gemini has done a first pass, and the analyst reviews a summarized case and responds from the same console.

A telecommunications organization described the new workflow to IDC: "An analyst picks up a ticket, and there's already an AI recommendation waiting. The human reads what the AI says: 'This is not a false positive, and here's why, and here are some actions I think you should perform.'"

With Gemini in Google Security Operations, IDC found analysts perform individual investigation tasks 48% more efficiently. The change also affects who can take a case. 

"Gemini's first triage and case summarization enable junior analysts to handle initial investigations that previously required senior involvement," a retailer told IDC.

### Improved team effectiveness

Minutes saved on each case add up across a team. According to IDC, the work these teams handle today would take 28.6 full-time employees without the platform, compared with the 17.7 doing it now — a 38% efficiency gain. The organizations also put off an average of 5.9 hires as their environments grew.

None of them reduced headcount to get there. An industrial automation manufacturer moved four of its 20 detection and response staff onto other security work, and a fintech company told IDC  it would otherwise need "10 to 12 people to do what 7 people do today."

### Agents in focus

Most of what IDC measured comes from Gemini assisting analysts inside their existing workflow: summarizing cases, writing queries, drafting reports. The next step is agents that take on an entire task and bring back a result for a person to review. 

Omdia's Technical First Look focused on three agents in Google Security Operations.

Here is what each agent does and how it benefits the security analyst:

| **Agent** | **What it does** | **Analyst benefit** |
| --- | --- | --- |
| [Threat Hunt agent](https://security.googlecloudcommunity.com/community-blog-42/announcing-public-preview-of-the-google-security-operations-threat-hunt-agent-8099) | Plans and runs a hunt for a chosen threat actor, campaign, malware family, toolkit, or MITRE ATT&CK technique. It builds the hypothesis from Google Threat Intelligence and MITRE ATT&CK, writes and runs the queries, follows up on findings, and summarizes the evidence in a case. | A manual hunt usually takes senior analysts multiple days to complete. Customers previewing the agent complete hunts in under 30 minutes on average. |
| [Detection Engineering agent](https://security.googlecloudcommunity.com/community-blog-42/announcing-public-preview-of-the-google-security-operations-detection-engineering-agent-8178) | Turns a threat report into detection coverage. It identifies the detection opportunities, generates labeled synthetic events to test existing rules safely in production, flags the gaps, and writes new rules for a person to review. | Reverse engineering an attack, then writing, testing, and deploying rules typically takes up to a week. The agent completed the full workflow in under 30 minutes. |
| [Parser Extension agent](https://security.googlecloudcommunity.com/community-blog-42/stop-writing-regex-how-to-create-parser-extensions-using-ai-8198?tid=8198&fid=42) | Takes a plain-English request, such as mapping a new log field to UDM, and generates the JavaScript parser extension, with a side-by-side view of the raw log and normalized output to validate before deployment. | Replaces time-consuming hand-written regular expressions (regex) and parser code with a conversational, natural language workflow that produces production-ready extensions in minutes. |

The Threat Hunt agent stands out because hunting usually falls to the most experienced, most expensive, and most time-constrained people in the SOC. 

"What used to take specialized teams or senior analysts up to a full day to complete can now be executed autonomously by the Threat Hunt agent in less than an hour," said Omidia.

![image 2](https://storage.googleapis.com/gweb-cloudblog-publish/images/image_2_2WKvRiy.max-1000x1000.png)

Figure 2: A completed Threat Hunt agent case in Google Security Operations, with the hunt subject, determination, and results summary

### Putting Gemini to work

IDC said that these results came from how the organizations deployed Gemini, and Omdia's hands-on testing points to the same foundations. Together, the two reports suggest four conditions for teams planning their own rollout:

1. **Consolidate and normalize telemetry first**. A first pass is only as good as the context behind it, and every agent Omdia tested worked from data already normalized and enriched with Google Threat Intelligence at ingest.
2. **Put the agent inside the workflow**. In IDC's words, assistance that requires leaving the investigation "competes with the investigation and loses."
3. **Keep a person reviewing the first pass and making the call**. The customers Omdia cites run the Detection Engineering agent in their deployment pipelines with a human review before any rule ships.
4. **Record baselines**. By monitoring detection time, coverage, and reporting hours before you deploy, you can show the value afterward.

Taken together, the two reports describe a new day for analysts. Cases arrive with the first pass already done, hunts and detection work that used to take a day or more finish in minutes, and the team doing all of it is the same size it was before.

Read the full IDC white paper, [The Business Value of Google Security Operations with Gemini](https://cloud.google.com/resources/content/idc-business-value-google-secops-gemini-report?e=48754805), and Omdia's Technical First Look, [Agentic Defense with Google SecOps](https://cloud.google.com/resources/content/omdia-agentic-defense-google-secops?e=48754805).
