---
title: "Impressive paper from Robbyant on physical AI.\n\n(bookmark it)\n\nRobot hands use a range of tactile se..."
source: "elvis(@omarsar0)"
category: "人工智能"
score: 82
published: "2026-11-11T02:33:38+08:00"
link: "https://x.com/omarsar0/status/2120223370470096952"
tags: ["LingBot-Touch", "触觉传感器", "机器人"]
---

# Impressive paper from Robbyant on physical AI.

(bookmark it)

Robot hands use a range of tactile se...

介绍Robbyant的LingBot-Touch触觉基座模型，用4983小时真实触觉数据预训练，跨新传感器迁移显著降低接触误差。

[阅读原文](https://x.com/omarsar0/status/2120223370470096952)

## 内容

Impressive paper from Robbyant on physical AI.  
  
(bookmark it)  
  
Robot hands use a range of tactile sensors, and a model trained on one sensor can struggle to transfer to another.  
  
That's a big challenge in robotics right now.  
  
LingBot-Touch is a foundation model to address this challenge. It was pretrained on 4,983 hours of real touch data.  
  
They tested it on the XHand1, a robot hand whose sensor the model never saw. The model stayed frozen. Only a small add-on was trained to find where the fingertip is pressed.  
  
On XHand1, the average contact-center error was 0.16 mm with LingBot-Touch versus 5.89 mm with FTP-1 using an XHand1-specific adapter. That's about a 97% reduction in error.  
  
It transfers because every sensor maps to the same virtual fingertip. Training also varies touch-point density and placement, so the model can't memorize one sensor.  
  
Better touch also makes robots better at tasks. Across six real-world XHand1 tasks, LingBot-VLA averaged 57.21% success both without tactile input and with raw tactile input, rising to 75.04% with LingBot-Touch features.  
  
In simulated RL, it scored highest on all twelve tasks. Plate spinning went from 0.5% to 97.4%.  
  
Has anyone seen a frozen touch model transfer to a new sensor like this?  
  
Paper: [arxiv.org/abs/2611.12806](http://arxiv.org/abs/2611.12806)  
  
Code: [github.com/Robbyant/lingb…](http://github.com/Robbyant/lingbot-touch)  
  
Weights: [huggingface.co/collections/ro…](http://huggingface.co/collections/robbyant/lingbot-touch)

![Tweet Image](https://pbs.twimg.com/media/HWyL612bIAI_sdt.jpg)

💬1🔄2❤️15👀1985📊5
