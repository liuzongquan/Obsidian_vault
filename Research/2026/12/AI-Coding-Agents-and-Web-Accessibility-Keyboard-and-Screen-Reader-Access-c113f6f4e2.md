---
title: "AI Coding Agents and Web Accessibility: Keyboard and Screen-Reader Access to Public-Benefit Forms"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02028"
tags: ["AI编程Agent", "网页无障碍", "键盘操作"]
---

# AI Coding Agents and Web Accessibility: Keyboard and Screen-Reader Access to Public-Benefit Forms

检验AI编程Agent改动的PR是否破坏表单键盘可访问性，发现项目自带检查漏检人工植入障碍。

[阅读原文](https://arxiv.org/abs/2612.02028)

## 内容

arXiv:2612.02028v1 Announce Type: cross
Abstract: A web form can pass an accessibility scan and still be impossible to finish by keyboard. We asked whether code changes by AI coding agents break keyboard completion of public-benefit application forms, and whether the projects' own checks and an accessibility scanner would notice. On three open-source applications, a scripted keyboard driver completed form tasks before and after each change, with a pointer driver as control. None of 41 merged agent pull requests that touch form code broke keyboard completion (0 of 41; 95% interval 0 to 9%), and none of 91 that touch interface or form code did (0 to 4%). One pull request introduced radio buttons with a non-standard keyboard pattern. None of 48 changes commissioned from two AI models broke completion (0 to 7%). We planted barriers by hand in one application; scripted runs confirmed ten keyboard barriers and four losses of information exposed to assistive technology. The project's linter, security scan and unit and controller tests reported none of the 14, and the scanner reported a new problem for one, a removed label, and for none of the keyboard barriers. Recorded NVDA speech was unchanged for eight of nine sampled pull requests and lacked something at the planted step for ten of the 14. Checked by hand, all ten keyboard barriers stopped the plain keyboard, while NVDA's browse mode got past all six tried. In these applications the AI changes kept keyboard access, but breaks like those we planted passed every project check we ran.
