---
title: "Introducing the Cloudflare PHP Capture the Flag challenge"
source: "The Cloudflare Blog"
category: "技术工程"
score: 62
published: "2026-10-27T21:00:00+08:00"
link: "https://blog.cloudflare.com/php-ctf/"
tags: ["PHP漏洞", "CTF", "WAF"]
---

# Introducing the Cloudflare PHP Capture the Flag challenge

Cloudflare推出PHP漏洞夺旗挑战赛，悬赏绕过WAF防护CVE-2026-109618等漏洞。

[阅读原文](https://blog.cloudflare.com/php-ctf/)

## 内容

Last week was one for the Internet security history books. First, [eight eMudhra intermediate certificates were compromised](https://blog.cloudflare.com/emudhra-certificate-compromise/), creating the possibility of forged certificates that could be used to impersonate servers. Then came [php2shell](https://blog.cloudflare.com/php-vulnerabilities-waf-protection/): serious vulnerabilities in PHP, the runtime behind a large portion of the Web.

Cloudflare worked around the clock as these events unfolded to protect our customers and help protect the Internet. We shipped client updates and [multiple mitigations](https://blog.cloudflare.com/emudhra-certificate-compromise/#our-response), updated our web application firewall (WAF) with new rules to block attackers from exploiting the PHP vulnerabilities, and introduced a new feature called [full transaction detection](https://blog.cloudflare.com/full-transaction-waf/).

As always in situations like this, these new capabilities were made available on all plans, including Free.

## Put our WAF to the test

Protecting systems from vulnerabilities like these is always an ongoing process, not a one-time event. The widespread adoption of AI allows attackers to discover new vectors with unprecedented speed and efficiency, so collecting real-world data to test our assumptions and strengthen defenses is essential.

That’s why today we're launching the [Cloudflare PHP Capture the Flag challenge](https://php-rce.cloudflare.app/), run through our [Bug Bounty program](https://hackerone.com/cloudflare). We've put a deliberately vulnerable PHP installation behind our WAF, and we're inviting security researchers on HackerOne to try to bypass the protections and capture a flag.

## How this Capture the Flag (CTF) works

We are keeping this simple. The challenge focuses on [CVE-2026-109618](https://www.cve.org/CVERecord?id=CVE-2026-109618) and [CVE-2026-109619](https://www.cve.org/CVERecord?id=CVE-2026-109619), the two PHP vulnerabilities behind [php2shell](https://blog.cloudflare.com/php-vulnerabilities-waf-protection/). The target runs stock [PHP 8.5.11](https://www.php.net/releases/8_5_11.php) (with standard PHP extensions), Apache 2 (via mod\_php), and an empty index.php inside a [Cloudflare Container](https://developers.cloudflare.com/containers/), with our default WAF protection rules for these vulnerabilities enabled in front of it. Inside the sandbox is a file called `/flag`.

The sandbox is reset every few minutes, including the flag file.

Your mission, should you choose to accept it: **bypass the WAF protections, exploit the PHP sandbox, and recover the contents of /flag**. You can use your own research tools. The [challenge page](https://php-rce.cloudflare.app/) has the environment details, scope, and flag verification form.

## Challenge requirements

This limited-time challenge is run via [Cloudflare's Bug Bounty program on HackerOne](https://hackerone.com/cloudflare?type=team). All aspects of this challenge are subject to HackerOne [terms](https://www.hackerone.com/terms/community) and the Cloudflare HackerOne [program rules](https://hackerone.com/cloudflare) the (“Bounty Terms”). If you find an eligible bypass, you must follow these requirements in order to claim the bounty:

1. All participants must sign up for a HackerOne account and review and agree to the Bounty Terms **before** participating in the CTF.
2. Demonstrate attacker-controlled PHP code or command execution inside the sandbox through an authorized POST request.
3. Use that remote code execution (RCE) to recover the current contents of /flag, then successfully verify the flag through [the CTF user interface](https://php-rce.cloudflare.app/#verification) (UI). Verify promptly before a reset; retain the successful result for later review.
4. Submit a private report to Cloudflare on HackerOne. Include PHP CTF in the title and provide:
   1. The endpoint, complete payload, and request sequence, preserving relevant headers, encoding, and body bytes.
   2. Raw request/response captures or a readable proof of concept sufficient to reproduce the full chain.
   3. An explanation of the WAF bypass, executed code or command, and how that execution recovered /flag.
   4. The attempt ID, successful UI verification result, and exploit/verification UTC timestamps. Include the flag privately if needed for verification.
   5. What makes the method or payload materially distinct, and related submissions you know about.

UI verification does not submit a [HackerOne](https://hackerone.com/cloudflare) report or establish reporting priority. File disclosure without RCE, RCE without successful flag recovery and UI verification, local-only exploits, rediscovery of the known PHP vulnerabilities, and WAF detection differences or partial chains without the full objective are not eligible.

Awards require a materially distinct bypass method or exploit payload, even for the same PHP CVE. New flags, resets, attempt IDs, or cosmetic changes—including equivalent encodings—do not qualify as unique. Equivalent submissions are duplicates even if unfixed; only the first complete, reproducible HackerOne report is considered. Cloudflare makes final duplicate and reward decisions.

We record attempted metadata and request payloads to help analyze reports, so please use test data only. Do not send credentials, personal information, or anything else you would not want included in a research record. Read Cloudflare’s [privacy notice](https://www.cloudflare.com/privacypolicy/) before testing.

Testing is authorized only against the challenge hostname's WAF-protected `/php/*` endpoints (POST method only). Other Cloudflare services, direct access to the underlying infrastructure, the upstream PHP project, and third-party systems are out of scope. No denial of service, high-volume scanning, persistence, social engineering, or attacks on other participants. If you get a 429 or 503, back off.

In the event of any conflict between this blog post and the Bounty Terms, the Bounty Terms shall prevail.

Cloudflare reserves the right to suspend or terminate this challenge at any time. Once the competition is removed from HackerOne, it is officially terminated, so please refer to the Cloudflare HackerOne page for the most up-to-date information on whether this challenge remains open.

## Not a substitute for patching

Our WAF protects you, but it is not a replacement for fixing vulnerable software. Response blocking can prevent exposed data from reaching an attacker, but it cannot undo actions already performed at the origin. If you run PHP, follow the [latest PHP security advisories](https://www.php.net/security/) and apply the relevant updates.

Last week was a reminder that helping build a better Internet often takes many people—researchers, maintainers, and teams across the industry—doing difficult, urgent work together.

We hope this challenge gives everyone a useful way to join in. Head over to [php-rce.cloudflare.app](https://php-rce.cloudflare.app/) if you want to participate: the flag is there, and we'd like to know if you can get it.
