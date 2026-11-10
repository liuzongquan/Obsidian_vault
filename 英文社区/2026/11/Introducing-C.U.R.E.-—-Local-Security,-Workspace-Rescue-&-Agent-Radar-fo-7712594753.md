---
title: "Introducing C.U.R.E. — Local Security, Workspace Rescue & Agent Radar for AI Developers"
source: "Hugging Face Forums"
category: "英文社区"
score: 64
published: "2026-11-10T19:42:39+08:00"
link: "https://discuss.huggingface.co/t/introducing-c-u-r-e-local-security-workspace-rescue-agent-radar-for-ai-developers/191685"
tags: ["C.U.R.E.", "本地Agent", "Rust"]
---

# Introducing C.U.R.E. — Local Security, Workspace Rescue & Agent Radar for AI Developers

开发者开源Rust编写的Windows工具C.U.R.E. v0.2.0，提供本地AI Agent监控、AI缓存清理与零遥测安全能力。

[阅读原文](https://discuss.huggingface.co/t/introducing-c-u-r-e-local-security-workspace-rescue-agent-radar-for-ai-developers/191685)

## 内容

When building with local AI agents, LLM pipelines, and automated coding tools, our local environments get messy fast: hidden caches, agent socket conduits, and huge temporary memory workspaces.

I’ve just open-sourced **C.U.R.E. v0.2.0**, a portable Windows security and workspace intelligence toolkit built in Rust.

**Features relevant to AI practitioners:**

* **AI Agent Monitoring:** Live radar for active local agents, task memory usage, and background conduits.
* **Storage Rescue:** Safely cleans and relocates massive AI/ML cache bloat across drives without breaking symlinks or environments.
* **Zero-Telemetry:** Completely local and air-gap safe — no telemetry or external network calls.

![:link:](https://emoji.discourse-cdn.com/apple/link.png?v=16 ":link:") **GitHub:** [GitHub - MadB0i/C.U.R.E: Catch stealth malware, obfuscated script droppers, and LOLBins that Windows Defender skips. 100% offline, zero-telemetry portable Windows security console, AI agent radar, and bit-for-bit storage rescue in Rust & Tauri. · GitHub](https://github.com/MadB0i/C.U.R.E)  
![:package:](https://emoji.discourse-cdn.com/apple/package.png?v=16 ":package:") **Release Binaries:** [Release C.U.R.E v0.2.0 — Portable Windows Security & Storage Rescue · MadB0i/C.U.R.E · GitHub](https://github.com/MadB0i/C.U.R.E/releases/tag/v0.2.0)

Feedback and stars are welcome! ![:rocket:](https://emoji.discourse-cdn.com/apple/rocket.png?v=16 ":rocket:")

![cure-preview](https://us1.discourse-cdn.com/hellohellohello/original/3X/c/1/c169812d353ee8c8156ad635b4ca68aa91576594.gif)

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/introducing-c-u-r-e-local-security-workspace-rescue-agent-radar-for-ai-developers/191685)
