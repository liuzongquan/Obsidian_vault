---
title: "Human Stamp: proof that a person, not the AI agent, approved a payment"
source: "Hugging Face Forums"
category: "英文社区"
score: 70
published: "2026-12-06T12:23:58+08:00"
link: "https://discuss.huggingface.co/t/human-stamp-proof-that-a-person-not-the-ai-agent-approved-a-payment/193205"
tags: ["Human Stamp", "Agent支付", "Freeze Receipt"]
---

# Human Stamp: proof that a person, not the AI agent, approved a payment

提出Human Stamp支付授权方案，先冻结Agent凭证再由人确认并生成签名冻结凭证。

[阅读原文](https://discuss.huggingface.co/t/human-stamp-proof-that-a-person-not-the-ai-agent-approved-a-payment/193205)

## 内容

AI agents are starting to shop and pay for people. When an agent asks a bank to pay, the bank often needs to know one thing: did a person really approve this payment? Today’s approvals (a push prompt, a passkey, a one-time code) show that a device or key was used. They don’t show what caused its use, and while the bank waits for the person, the agent usually keeps live access to the account. An agent that shares the person’s computer can press the prompt itself.

We wrote up a design called **Human Stamp**. The idea is an order of events:

1. The agent asks to pay.
2. The bank switches off every credential the agent could use, before anything else.
3. The person’s phone shows that exact payment.
4. The person taps once.
5. The bank signs one record, the **Freeze Receipt**, stating how far the switch-off reached and that it held for the whole approval. The payment runs only if the record holds.

[![fig1-approval-room](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/6/4/64e9d3801396762662a81dc668d884d1beb01bcb_2_690x462.jpeg)](https://us1.discourse-cdn.com/hellohellohello/original/3X/6/4/64e9d3801396762662a81dc668d884d1beb01bcb.jpeg "fig1-approval-room")

[![fig2-five-steps](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/0/c/0cc348668db6a10069a740a130e147e363e654bc_2_690x462.jpeg)](https://us1.discourse-cdn.com/hellohellohello/original/3X/0/c/0cc348668db6a10069a740a130e147e363e654bc.jpeg "fig2-five-steps")

Two extensions. First, the record is bound to evidence the bank can’t write alone: its own ledger, a log kept outside the bank, and the receiving bank.

[![fig3-witnesses](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/b/8/b8d58d26f2fb19d2546ab6b4495aad11b48e1e72_2_690x462.jpeg)](https://us1.discourse-cdn.com/hellohellohello/original/3X/b/8/b8d58d26f2fb19d2546ab6b4495aad11b48e1e72.jpeg "fig3-witnesses")

Second, the record travels to the merchant, which is paid with a single-use ticket for that one shop and that one amount, with the receipt inside. The agent only points to the bill; the bill comes from the merchant, signed, so text planted on a product page can’t change who gets paid or how much.

[![fig5-vision-belt](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/b/e/be75573d9e48e07697f58efcc23a8727baf7c2a7_2_690x462.jpeg)](https://us1.discourse-cdn.com/hellohellohello/original/3X/b/e/be75573d9e48e07697f58efcc23a8727baf7c2a7.jpeg "fig5-vision-belt")

It is meant for the exceptions (new payee, large payment, agent asking for more power), not routine payments inside a mandate.

[![fig6-boundary](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/b/2/b2ad6759c7a92fff320ec6e91978fc995bdbfa9c_2_690x462.jpeg)](https://us1.discourse-cdn.com/hellohellohello/original/3X/b/2/b2ad6759c7a92fff320ec6e91978fc995bdbfa9c.jpeg "fig6-boundary")

**Test-bench results** (simulated bank, phone, merchants and hostile agents exchanging real digital signatures; some attackers driven by commercial language models):

* Agent using its own key: 0 of 950 payments went through. Remote-control and input tools on the genuine phone: 0 of 1,900. Genuine approvals: 950 of 950.
* A copied approval key gave itself away at its first test.
* A receipt worded “no agent was running” was signed while false in 6 of 6 runs; wording limited to what the bank actually controls: 0 of 6.
* Ledger checks found 13,230 of 13,230 planted extra debits.
* Three language-model shoppers on pages with hidden instructions: no unapproved payment and no added item paid.

The paper covers the idea, the results and the limits (it’s a test bench, not a production system; the approving person was a script; a look-alike merchant is still a risk). Implementation details are held back.

**Full paper:** [Human Stamp: Bank-Signed Proof That a Person, Not an AI Agent, Approved a Payment | Benny Labs Foundation](https://bennylabs.org/human-stamp/paper/)

Feedback from anyone building agents or payment flows is very welcome. Banks, networks and payment companies who want the full technical detail can reach us at [b@bennylabs.org](mailto:b@bennylabs.org); we’re glad to walk through it under NDA.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/human-stamp-proof-that-a-person-not-the-ai-agent-approved-a-payment/193205)
