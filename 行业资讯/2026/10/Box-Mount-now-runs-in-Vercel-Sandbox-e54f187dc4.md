---
title: "Box Mount now runs in Vercel Sandbox"
source: "Vercel News"
category: "行业资讯"
score: 68
published: "2026-10-29T02:00:00+08:00"
link: "https://vercel.com/changelog/box-mount-now-runs-in-vercel-sandbox"
tags: ["Box Mount", "Vercel Sandbox", "文件读写"]
---

# Box Mount now runs in Vercel Sandbox

Vercel 沙箱新增 Box Mount，智能体可通过标准文件系统操作读写 Box 文件，目前处于私有预览。

[阅读原文](https://vercel.com/changelog/box-mount-now-runs-in-vercel-sandbox)

## 内容

Box Mount lets agents running in Vercel Sandbox read and write Box files through standard filesystem operations. It syncs a Box folder with a directory inside the sandbox. Unmount before you stop the sandbox, and everything the agent wrote is in Box after the sandbox is deleted.

The contract-review example uses AI Gateway to review a synthetic contract in Vercel Sandbox and save the review back to Box. The sync process and agent run as separate sandbox users, keeping the Box credentials separate from the agent's workspace.

Box Mount is in private preview. Request access from Box, then follow the [Box Mount documentation](https://vercel.com/docs/sandbox/ecosystem/box-mount) to set it up in Vercel Sandbox.

[Read more](https://vercel.com/changelog/box-mount-now-runs-in-vercel-sandbox)
