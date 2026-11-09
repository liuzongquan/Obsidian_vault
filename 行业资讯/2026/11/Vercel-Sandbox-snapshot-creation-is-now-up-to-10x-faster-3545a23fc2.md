---
title: "Vercel Sandbox snapshot creation is now up to 10x faster"
source: "Vercel News"
category: "行业资讯"
score: 68
published: "2026-11-10T05:00:00+08:00"
link: "https://vercel.com/changelog/vercel-sandbox-snapshot-creation-is-now-up-to-10x-faster"
tags: ["Vercel Sandbox", "快照10倍", "恢复提速50%"]
---

# Vercel Sandbox snapshot creation is now up to 10x faster

Vercel Sandbox 快照创建最多快10倍，中位耗时由4.4秒降至0.4秒内，恢复提速50%。

[阅读原文](https://vercel.com/changelog/vercel-sandbox-snapshot-creation-is-now-up-to-10x-faster)

## 内容

[Vercel Sandbox](https://vercel.com/docs/sandbox) now creates snapshots up to 10x faster. Median time to snapshot is under 0.4 seconds, down from 4.4 seconds. Snapshot restore speed has also improved by 50% from 500ms to 250ms at p50.

Snapshots are now able to write and restore by re-using frames within the Vercel Hive Snapshot (VHS) format. VHS now indexes data in a more efficient way which means that more read and write operations can be done in parallel. Snapshots can now restore more of your Sandbox base image in parallel with user data, leading to overall faster operations.

Persistent sandboxes, the default, snapshot automatically when a session stops and resume from the latest snapshot. This applies to all new snapshots, with nothing to configure. Existing snapshots keep the previous format.

Learn more in the [snapshots documentation](https://vercel.com/docs/sandbox/concepts/snapshots).

[Read more](https://vercel.com/changelog/vercel-sandbox-snapshot-creation-is-now-up-to-10x-faster)
