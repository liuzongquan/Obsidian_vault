---
title: "My Paranoid Coding Machine Setup"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 62
published: "2026-11-10T08:56:33+08:00"
link: "https://www.lesswrong.com/posts/6wenbjFjj8293PEdW/my-paranoid-coding-machine-setup"
tags: ["Agent隔离", "VM沙箱", "gVisor"]
---

# My Paranoid Coding Machine Setup

作者分享将 AI Agent 全部迁入 KVM 虚拟机、GPU 任务放独立沙箱的隔离配置方案。

[阅读原文](https://www.lesswrong.com/posts/6wenbjFjj8293PEdW/my-paranoid-coding-machine-setup)

## 内容

The combination of running AI agents which can install and run anything with supply chain attacks / [the Hackening](https://www.lesswrong.com/posts/iqgZaJMnmyDCYfnuC/the-hackening-1) has made me much more paranoid about my personal machine than I used to be. I've been slowly improving this, and finally moved all of my AI agents into a VM today. I'm sharing this to show how far you can take this, even if you have requirements like GPU access or the ability to run (something close enough to) Docker.

*This is a follow-up / longer version of* [*a recent shortform*](https://www.lesswrong.com/posts/kS5efcTP86EDTDbGh/brendan-long-s-shortform?commentId=wb8i468tNgdmmKqhY)*.*

![Diagram of a workstation (host). Outside it are two boxes: "My devices (Tailscale)" and "Internet".      Inside the host, an agent VM (KVM, 20 vCPU, 64 GB), whose QEMU process runs unprivileged and AppArmor-confined. It contains: agents and their web UI, as a user without root; rootless Podman for their containers; their credentials; a separate admin account agents can't reach; its own Tailscale node serving the web UIs; and a phone passed through over USB. Its firewall allows the internet and one port to the GPU box.      Next to it, a GPU box: its own no-login account running rootless Podman, containing a gVisor sandbox with SSH reachable only from this machine, a GPU job queue and jobs, a storage key scoped to one bucket, and nvproxy to the GPU driver. Its firewall allows the internet only.      Along the bottom: my account (desktop and browser, not in the docker or libvirt groups, sudo needs a password); text-to-speech (Docker, GPU worker in gVisor, no network); and the GPU (8 GB, shared with the desktop).      Arrows: my devices to the VM, labeled "web UIs over Tailscale"; the VM and the GPU box each to the internet; the VM to the GPU box through an SSH proxy; the VM to text-to-speech; the GPU box and text-to-speech to the GPU.      Footer: Secure Boot, Livepatch, unused kernel modules blocked, firewall inbound only over Tailscale.](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1794265650/lexical_client_uploads/htw9e57wek18lksyhl8m.png)

## Goals

I run Claude Code in [a custom harness](https://github.com/brendanlong/clawed-abode) which currently disables all permission prompts. I'm not really that worried about Claude doing something dangerous on purpose, but I worry about:

* Claude breaking something by accident (mistyping a command that turns into `rm -rf /`).
* Claude installing malware (most likely via a supply chain attack).

My biggest worry is kernel exploits giving attackers access to my user account, allowing them to install a keylogger and steal my password manager vault[[1]](https://www.lesswrong.com/posts/6wenbjFjj8293PEdW/my-paranoid-coding-machine-setup#fnul5hyl790io).

Claude needs the ability to run Docker for testing, and shared access to my GPU for ML work.

## Non-Goals

To get its work done, Claude needs access to many API keys (GitHub, OpenRouter, etc.). These keys are already as limited as they can be, and I limit the amount of API credits each key can access anyway because Claude doesn't understand the value of money.

## Agent VM

I moved Claude agents to an unprivileged user account inside of an unprivileged VM. Any user that can run Docker can easily get root access (and root access within the VM makes sandbox escape much easier) so agents use [rootless Podman](https://developers.redhat.com/blog/2020/09/25/rootless-containers-with-podman-the-basics) instead.

GPU drivers allow direct access to hardware, and assigning the GPU to a VM would prevent my computer from being used by humans, so the VM can't access the GPU directly.

![Clawed Abode web interface: a chat session titled "Server security hardening review", showing one of Claude's replies and a message box.](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1794270530/lexical_client_uploads/fn7e2col5geucanxugnf.png)

I access the UI for my agent harness from multiple devices over HTTPS via [Tailscale](https://tailscale.com/). Agents can serve files by putting them in a specific folder, and I can access files directly using [VS Code for the Web](https://code.visualstudio.com/docs/remote/vscode-web).

## GPU Container

For GPU usage, agents use [my GPU queueing tool](https://www.lesswrong.com/posts/PPzBbskPM2Baz7CL8/gpuc-a-single-user-gpu-queue-that-doesn-t-require-sudo) over SSH into an unprivileged container using [gVisor](https://gvisor.dev/) + nvproxy. This has an allowlist for Nvidia driver calls, which [reduces the attack surface](https://gvisor.dev/docs/user_guide/gpu/#nvproxy-security) for driver exploits (although imperfectly).

![The gpuc web dashboard. One host, "local", is reached over SSH at root@192.168.122.1, with its dispatcher seen 1 second ago and 0 of 1 GPUs free. Its RTX 3060 Ti 8 GB is busy, using 2404 MiB at 45% utilization. One job is running, normalizer-cleanups-listen, 11 seconds in, with Logs, Estimate, Limit, Preempt and Cancel buttons. Five finished jobs are listed from a day ago: four succeeded and pythia-smoke2 failed with exit 1.](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1794270557/lexical_client_uploads/rl9vlnzaeosgxhunhqgm.png)

Monitoring the GPU container via Tailscale.

## Production TTS Containers

I run [a Text-to-Speech service for my RSS reader](https://lionreader.com/demo/all?entry=text-to-speech) on this machine, since everything commercially available is either weirdly slow[[2]](https://www.lesswrong.com/posts/6wenbjFjj8293PEdW/my-paranoid-coding-machine-setup#fnmykem44dnsb) or ridiculously expensive. I decided to run [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) locally, but didn't want to expose a service containing C code[[3]](https://www.lesswrong.com/posts/6wenbjFjj8293PEdW/my-paranoid-coding-machine-setup#fntmicy476ypd) to the internet. I had Claude [rewrite the C code in Rust](https://github.com/brendanlong/optimized-kokoro), and (just in case) heavily sandbox the code with GPU access:

![Diagram of optimized-kokoro's deployment. At the top, a "Clients" box: Lion Reader, other apps, the demo page. An arrow labeled "text, HTTPS" runs from the clients down to the server, and one labeled "24 kHz PCM" runs back up.  Inside a host box are two containers side by side.  The server (Rust), a gVisor sandbox with 3 GB and 256 pids, handles HTTP, API keys and rate limits; text cleanup and sentence splitting; text to phonemes in all 9 languages, with espeak-ng and misaki ported to Rust; and a priority queue that streams audio back. It has no unsafe code of its own. It reads config and API keys (as secrets) and UniDic, and writes nothing. Its network is a bridge with a port published on 127.0.0.1:8880, with Tailscale or a Cloudflare tunnel in front.  The worker (PyTorch), a gVisor sandbox with 12 GB and 4 CPUs, runs Kokoro-82M in fp16 with torch.compile, batches queued requests, and re-validates every message. It never sees text or HTTP, only arrays of phoneme IDs. It reads model weights and a compile cache, and writes a 2 GB /tmp for the Triton cache. Its network is none, highlighted. It reaches the GPU through nvproxy (a CDI device).  Below them, a shared volume: a 1 MB tmpfs owned by nobody, mode 0700, holding only worker.sock. Arrows labeled "phoneme IDs, audio" run from the server into the volume and from the volume to the worker. A separate arrow runs from the worker to a GPU box labeled "host NVIDIA driver."  Footer: host runs rootful Docker with runtime runsc --directfs=false --host-uds=all; every container runs as user nobody with a read-only root, no capabilities and no-new-privileges.](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1794267653/lexical_client_uploads/sgeueujka6vkd8khsxx6.png)

The only port opened to the internet (via [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/)[[4]](https://www.lesswrong.com/posts/6wenbjFjj8293PEdW/my-paranoid-coding-machine-setup#fni236nrkrun)) is written entirely in Rust and has no privileges or GPU access. It talks to a separate container with GPU access (through gVisor + nvproxy, like my other GPU container) over a very simple binary protocol where the only inputs are tokenized phonemes (a list of numbers).

I'm still unsure if this piece is sufficiently paranoid, but I really like having fast TTS and don't want to spend $200+/mo for a cloud GPU (or to send my users' data to [other people's gaming machines](https://vast.ai/)).

## Gotchas

### Segfaults in the agent VM

This may have something to do with faulty hardware on my machine[[5]](https://www.lesswrong.com/posts/6wenbjFjj8293PEdW/my-paranoid-coding-machine-setup#fn028b58xzd3te), but switching from `host-passthrough` to `host-model` in libvirt fixed it for me.

### [File descriptor leak in gVisor](https://github.com/google/gvisor/pull/17011) with `directfs=false`

I was using this to avoid running the sandbox as root. Moving the GPU container to rootless Podman with directfs worked instead.

## Other Security Hardening

* Kernel updates are applied without restarting via [Ubuntu Pro](https://ubuntu.com/pro) / [Livepatch](https://ubuntu.com/security/livepatch) (free for up to 5 machines, although the agent VM counts for one).
* Secure Boot is enabled, using Canonical's signed driver modules.
* Several unused kernel modules are disabled, especially network protocols that I don't use (`sctp`, `rds`, `tipc` and `n_hdlc`).
* I removed my own account from the `docker` group to limit malware's impact on my own account, although a keylogger could still get past this.
* A firewall blocks all inbound requests except via Tailscale, and my Tailscale policy is fairly locked-down now: My personal devices can access each other via advertised services and (key-only) SSH; the agent VM can only access the TTS service.
* Package managers proxy installs through [Socket Firewall](https://socket.dev/features/firewall) (free), which warns or blocks known malware in packages.

## Next Steps

The biggest remaining security improvement for me is probably [running every application in a separate VM](https://www.qubes-os.org/), or at least running my browser in a VM (although I already use [the Snap version of Firefox](https://snapcraft.io/firefox), which does [some sandboxing](https://snapcraft.io/docs/explanation/security/security-policies/)).

I'm also slightly worried about Canonical or another vendor I depend on getting hacked and putting malware in the official repos. I haven't figured out how to mitigate this yet.

## Summary

If you're sufficiently paranoid, it's possible to have AI agents running on your machine while sandboxing them to a pretty acceptable level, even if they need GPU access and tools like Docker.

1. **[^](https://www.lesswrong.com/posts/6wenbjFjj8293PEdW/my-paranoid-coding-machine-setup#fnreful5hyl790io)**

   I intentionally don't keep 2FA keys in my password manager vault, so this wouldn't be entirely catastrophic, but most of my accounts don't use 2FA and it would still be very annoying to change hundreds of passwords.
2. **[^](https://www.lesswrong.com/posts/6wenbjFjj8293PEdW/my-paranoid-coding-machine-setup#fnrefmykem44dnsb)**

   [OpenRouter claims that Kokoro-82M's latency is <300 ms](https://openrouter.ai/hexgrad/kokoro-82m#performance), but in practice I was seeing several seconds, especially for longer inputs. My local machine using a low-end previous generation GPU responds in ~50 ms and processes at 200x realtime.
3. **[^](https://www.lesswrong.com/posts/6wenbjFjj8293PEdW/my-paranoid-coding-machine-setup#fnreftmicy476ypd)**

   [espeak-ng](https://github.com/espeak-ng/espeak-ng) CVEs that haven't been fixed in a released version: [CVE-2023-49990](https://nvd.nist.gov/vuln/detail/CVE-2023-49990), [CVE-2023-49991](https://nvd.nist.gov/vuln/detail/CVE-2023-49991), [CVE-2023-49992](https://nvd.nist.gov/vuln/detail/CVE-2023-49992), [CVE-2023-49993](https://nvd.nist.gov/vuln/detail/CVE-2023-49993).
4. **[^](https://www.lesswrong.com/posts/6wenbjFjj8293PEdW/my-paranoid-coding-machine-setup#fnrefi236nrkrun)**

   I chose Cloudflare Tunnel over Tailscale Funnel because it adds additional protections in front of your service, including an API key handled by Cloudflare before hitting a second API key handled by my service.
5. **[^](https://www.lesswrong.com/posts/6wenbjFjj8293PEdW/my-paranoid-coding-machine-setup#fnref028b58xzd3te)**

   My CPU is known to be flaky in some situations.

  
  
[Discuss](https://www.lesswrong.com/posts/6wenbjFjj8293PEdW/my-paranoid-coding-machine-setup#comments)
