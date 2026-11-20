---
title: "Persistent Identity in Person Tracking: Online Enrollment and Registered Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25283"
tags: ["行人跟踪", "在线注册", "IDF1"]
---

# Persistent Identity in Person Tracking: Online Enrollment and Registered Recognition

在PoseTReID上加入在线外观库匹配与冲突保护，注册SVM在十一条视频上IDF1达95.72%。

[阅读原文](https://arxiv.org/abs/2611.25283)

## 内容

arXiv:2611.25283v1 Announce Type: new
Abstract: We extend PoseTReID with online appearance-bank matching (Gallery) and a residual-conflict guard for registered SVM recognition. All methods use supplied ground-truth (GT) person boxes. We average all-box assessment IDF1/HOTA equally across videos. On six SportsMOT clips, StrongSORT leads standalone trackers (79.44/84.72%) and exceeds both Gallery variants. Over eleven videos, Gallery AIN (83.29/85.44%) and COPE (84.66/86.38%) exceed standalone trackers with complete results. This lead depends on two retrospectively added GTA development compilations and is absent on the original nine videos. Registered SVMs lead both cohorts among complete results, with AIN at 95.72/94.82% over eleven videos. They use every GT crop from approximately 20% of frames, including future appearances. On MOT20-03, registered AIN reached 96.80% IDF1 and assigned the correct enrolled name to 90.72% of assessment GT observations. Gallery and standalone trackers receive no per-video labelled enrollment. Both identity routes restore identities across internal title cards, but Gallery trails SORT on three videos (four in HOTA) and both SVMs trail SORT on MOT16-04/MOT20-03. Under six-clip persistent-only scoring, native Gallery gains 2.39 percentage points in mean IDF1 over a matched control, with lower correct-P coverage and 5.02 times as many encoder attempts. Pose gating is mixed; the guard's metric effect is not isolated.
