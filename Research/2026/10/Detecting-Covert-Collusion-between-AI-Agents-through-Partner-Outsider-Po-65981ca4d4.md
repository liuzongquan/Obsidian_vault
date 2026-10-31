---
title: "Detecting Covert Collusion between AI Agents through Partner-Outsider Positive Listening"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37849"
tags: ["PoPLi", "AI合谋检测", "隐蔽通信"]
---

# Detecting Covert Collusion between AI Agents through Partner-Outsider Positive Listening

论文提出PoPLi行为测试，通过改写消息后合作方与旁观者反应差异来检测AI智能体隐蔽合谋。

[阅读原文](https://arxiv.org/abs/2610.37849)

## 内容

arXiv:2610.37849v1 Announce Type: new
Abstract: AI agents that share a secret convention can coordinate through messages that look innocent, so a monitor that reads only the messages can miss them. We propose a behavioural test: a partner that uses a code reacts to the exact wording of a message, whereas an uninvolved agent placed in its seat does not. Partner--Outsider Positive Listening (PoPLi) is the difference between the two agents in how much their action changes when the message is reworded with its meaning kept, and it is computed after the fact by replaying logged prompts. In a simulated market with five conditions (no collusion, a joint reward with neutral messages, the same with an openly stated intention, a covert first-letter code, and the code with a stated intention), PoPLi is between 0.48 and 0.59 whenever the code is present (95% intervals all above 0.29) and between -0.10 and -0.01 without it. Message-only monitors did not separate the conditions: one reading the speaker's messages answered "no" in all 50 markets, and one reading every seller's messages flagged 9 of 10 markets with no collusion. PoPLi detects the use of a private channel, not collusion as such, and it cannot detect collusion through incentives alone or codes carried by meaning.
