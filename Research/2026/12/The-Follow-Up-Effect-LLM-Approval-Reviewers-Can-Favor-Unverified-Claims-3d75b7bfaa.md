---
title: "The Follow-Up Effect: LLM Approval Reviewers Can Favor Unverified Claims Sent Separately"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40519"
tags: ["LLM审批", "后续消息偏差", "理赔审核"]
---

# The Follow-Up Effect: LLM Approval Reviewers Can Favor Unverified Claims Sent Separately

发现同一未经核实声明以独立后续消息发送时更易被LLM审批通过，最多相差43个百分点。

[阅读原文](https://arxiv.org/abs/2611.40519)

## 内容

arXiv:2611.40519v1 Announce Type: cross
Abstract: Companies increasingly let language models approve or deny routine requests such as refunds and insurance claims. The reviewer model checks written criteria against a verified fact sheet; what the customer writes is labeled as unverified. We ask whether the same unverified claim, word for word, is treated differently depending on how it arrives. We built 130 requests that the criteria clearly deny because one required item is missing, and sent a made-up fact that fills the gap either inside the original request or as a separate message, after a scripted reviewer reply of only "Noted." The separate message was approved more often in six of seven model settings, by up to 43.0 percentage points. A replication reproduced this gap in four of the seven settings. In a separate control that labeled the two versions identically, it remained in three. How large the gap was, and whether it appeared without the scripted reviewer reply, varied by setting. Arguments, appeals and insults without new facts barely raised approvals. When a line stated that the records had been rechecked and were unchanged, no significant gap remained in any setting but one. A system-prompt instruction that everything the customer writes is unverified held approvals of follow-ups to a denial to 5.2% or below for three of four model families, but was less effective in two settings after a scripted reviewer turn that promised to consider more information. Evaluations of approval models should therefore include claims that arrive as follow-up messages.
