# RedotPay Card Checkout Field & Fee Reference (2026)

An independent, evidence-bounded technical reference documenting **RedotPay card-checkout promo fields**, **registration referral vs. card promo boundaries**, and **dated pre-payment fee previews** (not affiliated with RedotPay).

> **Interactive guides & full country/troubleshooting matrices:**
> - Quick card-checkout code reference & live demos: **[redotpaypromocode.com/redotpay-promo-code/](https://redotpaypromocode.com/redotpay-promo-code/)**
> - Country eligibility, AI subscription billing & troubleshooting hub: **[redotpayhelp.com/promo-code](https://redotpayhelp.com/promo-code)**

---

## 1. The Three Distinct Code Fields in the RedotPay App

Most "code not working" reports happen because users enter a card-order code into the registration referral field or the Send transfer field. Each stage has its own field and scope:

| Stage in App | Exact Field Name | Applicable Code | Scope & Boundary |
| --- | --- | --- | --- |
| **Virtual Card Order** | `Card applications` → `Promo code` | **`OFFER`** *(backup: `SAVE2`)* | Eligible virtual-card issuance fee only |
| **Physical Card Order** | `Card applications` → `Promo code` | **`OFFERS`** *(backup: `DZ100`)* | Eligible physical-card issuance fee only (shipping checked separately) |
| **New Account Sign-Up** | `Referral code (Optional)` | **`sm9eq`** ([invite link](https://url.hk/i/en/sm9eq)) | Registration-stage welcome offer; does **not** discount card checkout |
| **First Eligible Transfer** | `Send` → `Have a promo code?` | Separate Send offer | First-transfer fee offer only; card codes do **not** apply here |

Detailed screen-by-screen walkthrough: [Where to enter a RedotPay promo code](https://redotpaypromocode.com/where-to-enter-redotpay-promo-code/).

---

## 2. Dated Pre-Payment Checkout Previews

All fee changes below are **operator-recorded pre-payment app previews** (payment completion and card issuance were unconfirmed; your own app total always controls):

| Tier | Code | Card Type | List Fee | Displayed Total | Preview Date | Reference |
| --- | --- | --- | --- | --- | --- | --- |
| **Primary** | `OFFER` | Virtual Card | $10.00 | **$8.00** ($2 off) | 2026-12-25 | [D04 Promo Hub](https://redotpaypromocode.com/redotpay-promo-code/) |
| **Primary** | `OFFERS` | Physical Card | $100.00 | **$80.00** ($20 off) | 2026-12-25 | [D04 Promo Hub](https://redotpaypromocode.com/redotpay-promo-code/) |
| **Backup** | `SAVE2` | Virtual Card | $10.00 | **$8.00** ($2 off) | 2026-12-23 | [What is SAVE2](https://redotpaypromocode.com/what-is-save2/) |
| **Backup** | `DZ100` | Physical Card | $100.00 | **$80.00** ($20 off) | 2026-12-23 | [What is DZ100](https://redotpaypromocode.com/what-is-dz100/) |

Machine-readable JSON mirror: see [`codes.json`](./codes.json) or the live feed at `https://redotpaypromocode.com/codes.json`.

---

## 3. Country & AI Subscription Verification Boundaries

Do not collapse country availability into a single "works / doesn't work" label. Check these four stages separately before depositing funds:

1. **Account & KYC eligibility** — confirm your country and ID document are accepted in-app before funding.
2. **Virtual issuance vs. physical delivery** — a virtual card offer does not imply physical shipping to your address.
3. **Wallet & merchant acceptance** — Apple Pay, Google Pay, and recurring SaaS/AI merchants (ChatGPT Plus, Claude, Gemini) enforce independent BIN and billing-address checks.
4. **Checkout discount confirmation** — pause before tapping Pay if the expected discount line does not appear.

Regional & AI billing deep dives on [RedotPayHelp.com](https://redotpayhelp.com/):
- [AI Subscriptions in Pakistan (ChatGPT / Gemini)](https://redotpayhelp.com/countries/pakistan/ai-subscription-payments)
- [AI Subscriptions in the UAE (RedotPay vs. Jaywan / Bank Cards)](https://redotpayhelp.com/countries/uae/ai-subscription-payments)
- [AI Subscriptions in Egypt (Virtual-Card FX Checks)](https://redotpayhelp.com/countries/egypt/ai-subscription-payments)
- [Troubleshooting: RedotPay Promo Code Not Working](https://redotpaypromocode.com/redotpay-promo-code-not-working/)

---

## Disclaimer

This repository is an independent documentation resource and is **not** affiliated with or endorsed by RedotPay. Always download RedotPay from official app stores and treat the final fee and terms shown inside the app as authoritative.
