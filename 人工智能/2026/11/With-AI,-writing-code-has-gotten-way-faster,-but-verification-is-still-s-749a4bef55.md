---
title: "With AI, writing code has gotten way faster, but verification is still slow, especially waiting on G..."
source: "Tw93(@HiTw93)"
category: "人工智能"
score: 65
published: "2026-11-02T21:57:00+08:00"
link: "https://x.com/HiTw93/status/2117254652404044064"
tags: ["GitHub Actions", "CI加速", "提示词"]
---

# With AI, writing code has gotten way faster, but verification is still slow, especially waiting on G...

分享一段提示词，让Agent系统性优化GitHub Actions的CI耗时。

[阅读原文](https://x.com/HiTw93/status/2117254652404044064)

## 内容

With AI, writing code has gotten way faster, but verification is still slow, especially waiting on GitHub Actions CI. I spent this afternoon giving the CI for Mole, Kaku and Pake a full overhaul, and the results were great, so I want to share what I learned.  
  
Just copy the prompt below and hand it to your agent, and let's see how much time it saves you.  
  
Speed up this repo's GitHub Actions as much as possible without dropping any necessary tests or checks.  
  
1. Start by using gh to pull the last 50 runs and split each job into three phases: queue, setup and the actual test run. Look for patterns. Often the slow part is setup, not the tests themselves.  
2. When a PR gets several pushes in a row, only run the latest one and cancel the older runs with cancel-in-progress. Don't do this on main, though: every commit on main needs a complete run before a release.  
3. Commits that only touch the README or docs shouldn't trigger CI, so filter them out with paths. Watch out: a required check that gets skipped stays pending and blocks the PR from merging, so plan for that up front.  
4. Prefer the built-in caching in setup actions: turn on cache in setup-node, setup-go has it on by default, and use Swatinem/rust-cache for Rust. Each repo only gets 10 GB of cache, so don't put anything in there you won't actually reuse.  
5. Build twice in a row locally. The second build should take almost no time. If something still takes time, something is set up wrong, like a Dockerfile that copies the whole repo before installing dependencies, or a build script watching a file that doesn't exist. Check for anything similar.  
6. Download prebuilt tools instead of compiling them on the spot with go install or cargo install, which eats a lot of time.  
7. Run jobs that don't depend on each other in parallel, remove needs edges that don't pass any data, and split your longest test suite across multiple machines.  
8. Free accounts can run at most 5 macOS jobs at once, shared across all workflows. Move anything that doesn't care about the OS, like formatting, linting and dependency audits, over to Ubuntu.  
9. Don't do the same work twice, and don't do work you don't need. If another job already ran a check, don't run it again, and a job that only builds the frontend doesn't need to pull the whole Rust cache.  
10. Once you're done, push and watch how the runs actually perform. Look at the timings, find the patterns, then do another pass to catch what you missed and get it as good as it can be. Finally, show me a before and after comparison.

💬30🔄14❤️190👀16626📊80
