---
title: "AVCodeEdit: Benchmarking Coding Agents on Audio-Video Editing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41298"
tags: ["AVCodeEdit", "音视频编辑", "编码Agent"]
---

# AVCodeEdit: Benchmarking Coding Agents on Audio-Video Editing

发布AVCodeEdit，含1026个音视频编辑任务，评估编码Agent的多模态编辑能力。

[阅读原文](https://arxiv.org/abs/2611.41298)

## 内容

arXiv:2611.41298v1 Announce Type: new
Abstract: Code-based audio-video editing offers precise control over visual and audio content, enabling flexible modifications across extended timelines. Advances in multimodal agents have made such editing increasingly practical, requiring the integration of multimodal understanding, instruction following, temporal reasoning, and programmatic reconstruction. Yet existing code-based video benchmarks primarily focus on video generation or visual-only reconstruction in specific domains, leaving these combined capabilities insufficiently evaluated in audio-video editing. We introduce AVCodeEdit, a benchmark comprising 1,026 editing tasks with 3,024 editing goals, accompanied by 35,048 fine-grained checklist items. The benchmark spans 11 video categories and 28 subtypes and defines a comprehensive taxonomy of 38 editing operations across joint audio-video, video-only, non-speech audio, and speech editing, covering both local and global modifications across varying video lengths and complexity levels. Our dual-level evaluation combines objective and subjective metrics. Objective evaluation measures video and audio quality, cross-modal correspondence and synchronization, and output validity. Subjective evaluation uses checklists to evaluate edit correctness and the reconstruction fidelity of content outside the requested modifications, alongside five dimensions of audiovisual quality. Evaluations of 13 proprietary and open-weight model configurations reveal persistent challenges in edit correctness, reconstruction fidelity, and overall audiovisual quality, particularly for audio and cross-modal requirements. Code and dataset are released at https://avcodeedit.github.io.
