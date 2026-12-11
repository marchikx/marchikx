# Andrii Marchuk

I fix systems that lose money when webhooks, payments, or LLM calls fail.  
**See it:** [open the live console and press button 1](https://marchikx.github.io/ops-hq-demo/).  
**Contact:** [tell me what broke yesterday](https://github.com/marchikx/marchikx/issues/new?template=hire.md) — reply ≤24h (Málaga, Spain).

### Failure notes

One failure per note: what breaks, a test that reproduces it, the fix, and what was left out on purpose.

- [Partial refund marked as a full refund](https://github.com/marchikx/stripe-payments-ledger/blob/main/docs/failure-notes/partial-refund-marked-full.md) — stripe-payments-ledger
- [Worker crash between delivery and ack](https://github.com/marchikx/webhook-relay/blob/main/docs/failure-notes/crash-between-delivery-and-ack.md) — webhook-relay
- [Shopify order edited after its Xero invoice](https://github.com/marchikx/n8n-workflow-pack/blob/main/docs/failure-notes/order-edited-after-invoice.md) — n8n-workflow-pack
- [n8n retry rejected as a replay](https://github.com/marchikx/n8n-crm-control-plane/blob/main/docs/failure-notes/retry-rejected-as-replay.md) — n8n-crm-control-plane
- [Parallel calls overshoot the daily hard cap](https://github.com/marchikx/llm-guardrails/blob/main/docs/failure-notes/parallel-calls-overshoot-cap.md) — llm-guardrails

### Check it in five minutes

1. [Live console](https://marchikx.github.io/ops-hq-demo/): press **1. Fail a webhook**, **2. Accept a payment**, **3. Block an LLM call**. Each runs the matching library in the browser and explains the result in one sentence.
2. Open one failure note above: what broke, the test, the fix, what was left out.
3. Clone [webhook-relay](https://github.com/marchikx/webhook-relay) and run `npm ci && npm run verify`; `git log` shows the test committed before the fix.

### Pick by need

| You need | Open |
|---|---|
| Webhooks that retry instead of vanishing | [webhook-relay](https://github.com/marchikx/webhook-relay) |
| Stripe events that don’t double-apply | [stripe-payments-ledger](https://github.com/marchikx/stripe-payments-ledger) |
| LLM spend that can’t blow a daily cap | [llm-guardrails](https://github.com/marchikx/llm-guardrails) |
| Next.js CSRF / SSRF helpers | [nextjs-security-kit](https://github.com/marchikx/nextjs-security-kit) |
| Shopify order → Xero invoice once, edits flagged (n8n) | [n8n-workflow-pack](https://github.com/marchikx/n8n-workflow-pack) |
| Signed n8n actions → HubSpot / Pipedrive / Salesforce | [n8n-crm-control-plane](https://github.com/marchikx/n8n-crm-control-plane) |
| Perfex CRM → n8n without dropped events | [perfex-n8n-bridge](https://github.com/marchikx/perfex-n8n-bridge) ([packaged on Gumroad](https://soluradev.gumroad.com/l/perfex-n8n-bridge)) |
| All three libraries in one browser page | [ops-hq-demo](https://github.com/marchikx/ops-hq-demo) |

webhook-relay, stripe-payments-ledger, llm-guardrails, n8n-crm-control-plane, nextjs-security-kit and ops-hq-demo each run `npm ci && npm run verify` (typecheck, then tests; the same command runs in CI). n8n-workflow-pack runs `node test/run.mjs` against a real n8n. MIT.

<details>
<summary>Other public repos</summary>

[intent-radar](https://github.com/marchikx/intent-radar) · [ted-tender-radar](https://github.com/marchikx/ted-tender-radar) · [solura-ai-bot](https://github.com/marchikx/solura-ai-bot) · [affiliate-core-saas](https://github.com/marchikx/affiliate-core-saas) · [redline-detailing-landing](https://github.com/marchikx/redline-detailing-landing)

</details>
