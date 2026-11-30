---
title: "Lecture Capture as a Classroom Sensor: Automated Attendance and Participation from Existing Recordings in an MBA Course"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36496"
tags: ["课堂录制", "自动考勤", "声纹识别"]
---

# Lecture Capture as a Classroom Sensor: Automated Attendance and Participation from Existing Recordings in an MBA Course

利用MBA课堂既有录播构建自动考勤与参与度流程，可识别多数在场学生但无法判断缺席。

[阅读原文](https://arxiv.org/abs/2611.36496)

## 内容

arXiv:2611.36496v1 Announce Type: new
Abstract: Business schools record nearly every class, yet attendance is still taken on paper and class participation is graded from memory. We ask how much of both can be recovered automatically from recordings that already exist. Using five two-hour sessions of one section (58 students) of a required MBA leadership course, captured by the school's Panopto lecture-capture system, we built an open pipeline that (i) finds when the moving room camera shows students, (ii) recognises faces against seating-chart photographs, (iii) transcribes speech with the class list as hints, (iv) separates the instructor's voice, and (v) names student voices by pairing the instructor's name calls with the voice that answers, then carrying those voiceprints across classes. Matching every face against all four sections of the course lets us count identification errors without hand labels. At 1080p, 0 of 1,393 named faces were certainly wrong; at the more common 576p, a 3-second presence rule held certain errors to 3 across five classes (approximately 2% estimated). Across the five classes 55 of 58 students were recognised at least once, but the camera showed the class only 11-33% of the time, so the system establishes who was present, not who was absent. Reading three frames per student shot found 79-86% of the students a full scan finds, in 44-61 s. Voiceprints seeded by name calls separated speakers well (median similarity 0.70 for the same student, 0.09 for different students) and named the right student in every held-out test (4 of 4 with a face check, 6 of 6 without); no visual cue (gaze, mouth motion, centrality, size) could pick the speaker among a median of 16 faces. The core steps take about 10 minutes per class on one laptop, most of it transcription. We also document data-quality problems in production lecture capture and the infrastructure that would close the remaining gaps.
