---
title: "Cloudflare Fundamentals - Recover access to your User Profile after losing your 2FA device."
source: "Cloudflare Developers"
category: "Cloudflare"
score: 68
published: "2026-12-04T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-12-03-self-serve-user-recovery/"
tags: ["Cloudflare", "2FA恢复", "账号安全"]
---

# Cloudflare Fundamentals - Recover access to your User Profile after losing your 2FA device.

Cloudflare上线自助账号恢复中心，可通过账单与支付信息验证找回丢失2FA的账户。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-12-03-self-serve-user-recovery/)

## 内容

If you lose your two-factor authentication (2FA) device and backup codes, you can now recover your Cloudflare user profile without contacting Support. Recovery requires an email verification code, the charge amount in USD and charge date from your most recent invoice, and the payment details on file(card or PayPal).

#### What's new

* **Recovery center**: The [Recovery center ↗︎](https://dash.cloudflare.com/account-recovery) brings all user profile recovery options together in one place. Get help if you forget your password, lose your 2FA device, lose access to your sign-in email, or forget which email you use to sign in.
* **Billing verification**: You confirm ownership of your email address with a one-time code. You then enter the charge amount(USD) and charge date from your most recent invoice, along with the payment details on file(card or PayPal). For card payments, provide the last four digits and expiration date.
* **24-hour cooling-off period**: After verification, there is a 24-hour wait before Cloudflare removes 2FA from your profile. Cloudflare will email you a cancellation link in case you did not request recovery.

To start recovery, select Trouble Signing In on the Cloudflare dashboard login page or go directly to the [Recovery center ↗︎](https://dash.cloudflare.com/account-recovery).

![Recovery center with options for a forgotten password, lost 2FA device, lost email access, and forgotten sign-in email](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=1160,height=814,format=webp/_astro/recovery-center.CVgKFtMC.png)

For more information, refer to [Account recovery](https://developers.cloudflare.com/fundamentals/user-profiles/account-recovery/) and [Two-factor authentication](https://developers.cloudflare.com/fundamentals/user-profiles/2fa/).
