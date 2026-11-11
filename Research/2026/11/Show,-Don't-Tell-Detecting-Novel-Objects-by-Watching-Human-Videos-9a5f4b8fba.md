---
title: "Show, Don't Tell: Detecting Novel Objects by Watching Human Videos"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.12751"
tags: ["机器人示教", "新物体检测", "自监督"]
---

# Show, Don't Tell: Detecting Novel Objects by Watching Human Videos

提出“Show, Don't Tell”自监督流程，从人类演示视频自动构建数据集并训练新物体检测器。

[阅读原文](https://arxiv.org/abs/2603.12751)

## 内容

arXiv:2603.12751v2 Announce Type: replace
Abstract: How can a robot quickly identify and recognize new objects shown to it during a human demonstration? Existing closed-set object detectors frequently fail at this because the objects are out-of-distribution. While open-set detectors (e.g., VLMs) sometimes succeed, they often require expensive and tedious human-in-the-loop prompt engineering to uniquely recognize novel object instances. In this paper, we present a self-supervised system that eliminates the need for tedious language descriptions and expensive prompt engineering by training a bespoke object detector on an automatically created dataset, supervised by the human demonstration itself. In our approach, "Show, Don't Tell," we show the detector the specific objects of interest during the demonstration, rather than telling the detector about these objects via complex language descriptions. By bypassing language altogether, this paradigm enables us to quickly train bespoke detectors tailored to the relevant objects observed in human task demonstrations. We develop an integrated on-robot system to deploy our "Show, Don't Tell" paradigm of automatic dataset creation and novel object-detection on a real-world robot. Empirical results demonstrate that our pipeline significantly outperforms state-of-the-art detection and recognition methods for manipulated objects, leading to improved task completion for the robot.
