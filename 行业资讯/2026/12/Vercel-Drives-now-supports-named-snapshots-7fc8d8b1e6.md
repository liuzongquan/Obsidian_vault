---
title: "Vercel Drives now supports named snapshots"
source: "Vercel News"
category: "行业资讯"
score: 60
published: "2026-12-05T04:00:00+08:00"
link: "https://vercel.com/changelog/vercel-drives-now-supports-named-snapshots"
tags: ["Vercel Drives", "命名快照", "沙箱"]
---

# Vercel Drives now supports named snapshots

Vercel Drives 支持创建命名只读快照，可多沙箱挂载或派生为可写盘，按存储计费。

[阅读原文](https://vercel.com/changelog/vercel-drives-now-supports-named-snapshots)

## 内容

You can now create named snapshots of a [Vercel Drive](https://vercel.com/docs/drives). Each one is a read-only copy of the drive's contents at the moment you create it. Later writes to the drive don't change it. You can mount the snapshot in multiple sandboxes at once, or fork it into a new writable drive to continue from that point.

Until now, a drive snapshot lasted only as long as the sandbox that mounted it. `drive.snapshot()` still works that way.

With Vercel CLI 68.3.0 or later, run:

Update `@vercel/drives` and `@vercel/sandbox` for TypeScript, or `vercel-drives` and `vercel-sandbox` for Python, then run:

Each named snapshot is billed as drive storage for its used size until you delete it. You can also view and delete a drive's named snapshots in the Vercel dashboard.

Named snapshots are separate from Sandbox snapshots, which save a sandbox's whole filesystem. See [when to use drives vs Sandbox snapshots](https://vercel.com/docs/sandbox/concepts/drives#when-to-use-drives-vs-snapshots).

Named snapshots are available on Hobby, Pro, and Enterprise plans. Learn more in the [Drives documentation](https://vercel.com/docs/sandbox/concepts/drives#snapshots).

[Read more](https://vercel.com/changelog/vercel-drives-now-supports-named-snapshots)
