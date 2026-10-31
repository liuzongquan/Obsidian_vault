---
title: "Remote Development in 2026.3: What’s New?"
source: "The JetBrains Blog"
category: "人工智能"
score: 60
published: "2026-10-30T23:55:39+08:00"
link: "https://blog.jetbrains.com/platform/2026/10/remote-development-in-2026-3-what-s-new/"
tags: ["远程开发", "JetBrains", "2026.3"]
---

# Remote Development in 2026.3: What’s New?

JetBrains 2026.3把远程开发会话管理内置到IDE，支持原生OpenSSH连接。

[阅读原文](https://blog.jetbrains.com/platform/2026/10/remote-development-in-2026-3-what-s-new/)

## 内容

Working on a remote machine should feel just like working on a local project: open it, start coding, and pick up where you left off. In 2026.3, JetBrains IDEs move closer to that goal. You can now start and manage remote sessions directly inside the IDE, connect over SSH using native OpenSSH, and begin working on a remote project while the full remote IDE is still being prepared.

## Remote development sessions are now part of your IDE

You no longer need to open JetBrains Gateway or use the Toolbox App as a separate starting point for remote development. From the *Home* screen, your recent remote projects now appear alongside your local ones – marked with a “terminal” icon so they are easy to spot.

![](https://blog.jetbrains.com/wp-content/uploads/2026/10/image-24.png)

First-time connections to a remote host can be initiated from the top menu, under *File* | *Connect to Remote*, or from the *Home* screen. The *Connect to Remote* option in the *Projects* widget starts a simple two-step dialog:

![](https://blog.jetbrains.com/wp-content/uploads/2026/10/image-25.png)

After connecting to a remote host, you can either open a specific project residing on a remote machine or launch the IDE right away.

If this is your first time connecting, the remote backend will be installed automatically, or updated to a new version if needed.

![](https://blog.jetbrains.com/wp-content/uploads/2026/10/image-26.png)
![](https://blog.jetbrains.com/wp-content/uploads/2026/10/image-27.png)

You will be guided through this setup, getting you into your code faster than before. While the existing remote backend model remains unchanged, the entire connection and session management experience now lives inside the IDE.

The new in-IDE workflow also includes a few practical path-handling features: paths beginning with ~ are now correctly interpreted as remote home directories in both the full connection flow and Light Mode. Together, these updates make it easier to select project directories using familiar syntax without accidentally resolving paths against your local machine.

![](https://blog.jetbrains.com/wp-content/uploads/2026/10/image-28.png)

*Note: This initial implementation focuses on SSH connections to supported remote environments.*

Our goal was simple: make your IDE the single place where you start, manage, reconnect, and return to remote projects – no additional tools or applications required. Your daily remote development workflow is now available in one click: Just open your remote project from the *Recent Projects* list, and you are good to go.

## Connect with the SSH setup you already use

SSH is fundamental to many JetBrains IDE workflows, including remote development, terminal access, and remote host integrations. In v2026.3, JetBrains IDEs introduce native OpenSSH support as an option for SSH connections.

![](https://blog.jetbrains.com/wp-content/uploads/2026/10/image-29.png)

This update eliminates the need to rely exclusively on a custom JetBrains SSH implementation. Instead, you can take advantage of the compatibility, ecosystem, and maintenance of OpenSSH. Building on a broadly adopted and actively maintained ecosystem means we no longer need to independently implement, patch, and track every single SSH compatibility and security concern within the IDE.

Additionally, the new in-IDE Remote Development picker brings together connections from your recent history, Toolbox, OpenSSH, and IDE settings, making it easier to reuse existing SSH setups and connect quickly.

![](https://blog.jetbrains.com/wp-content/uploads/2026/10/image-30.png)

Native OpenSSH support extends the range of authentication mechanisms and SSH features available to JetBrains IDE users. As this integration matures, OpenSSH will become the default SSH implementation in upcoming releases.

## Start working while the remote IDE gets ready

Starting a remote project usually involves a waiting period while the remote IDE is downloaded, installed, and launched. In v2026.3, we are cutting down this downtime: When you connect to a remote project using the new in-IDE flow, the IDE immediately launches an embedded client and starts the session in Light Mode while the remote IDE is downloading, installing, and launching.

![](https://blog.jetbrains.com/wp-content/uploads/2026/10/image-31.png)

Light Mode gives you instant access to the project and provides the essential tools you need right away. You can explore the remote project, open and edit files, use the terminal, and search through files and their content. The IDE remains responsive from the moment the connection is established, giving you useful access to your workspace.

Light Mode intentionally focuses on the basics. Once the remote IDE is ready, your IDE will transition seamlessly from Light Mode to Smart Mode. All work started in Light Mode will be preserved. You can continue working without closing the project, repeating actions, or restarting your workflow manually.

In this release, Light Mode is supported exclusively on Linux remote hosts in GoLand, IntelliJ IDEA, PhpStorm, PyCharm, RubyMine, RustRover, and WebStorm. CLion and Rider are not yet supported.
