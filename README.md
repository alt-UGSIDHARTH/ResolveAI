# ResolveAI — Restaurant Support Resolution Agent

**Team Breaking Loop** · Code Relay 5.0 (IIT Bhubaneswar) · Agentic AI × TrueFoundry track

ResolveAI is an AI agent that resolves restaurant support tickets end-to-end — wrong items,
cancelled-order refunds, double charges, late deliveries, missing items, allergy complaints —
while **pausing for human approval before any irreversible action** such as a refund.

> The agent does the legwork. A human still says yes to the money.

## The problem

Restaurant platforms handle thousands of support tickets a day. Most are routine — a missing
item, a late delivery, a refund that never fired — yet each one waits in a queue for a human
agent to look up the order, check the payment, apply the refund policy and type a reply.
Average handling time is ~14 minutes, and refunds are exactly the action you cannot let an
unsupervised model execute.

## How ResolveAI works

1. **Ticket received** — complaint classified, customer history recalled from memory.
2. **Fetch order context** — `orders-mcp.get_order` pulls items, timestamps, delivery status.
3. **Fetch billing** — `billing-mcp.get_billing` verifies what was actually captured and whether
   a refund already exists (duplicate-refund guardrail).
4. **Diagnose** — the agent reasons over order + billing + refund-policy Skill.
5. **Propose resolution** — a concrete action with amount and justification.
6. **✋ Tool Approval pause** — `process_refund` / `cancel_order` are approval-gated tools in the
   TrueForge harness. The run halts; a human approves, edits the amount, or rejects.
7. **Execute** — only the approved action runs; the customer is notified.
8. **Resolution report** — diagnosis, action, follow-ups and timing filed to the audit log.

Failure handling is built in: if a tool call times out (try ticket **T-1044**, the double-charge
case), the agent retries with backoff and the recovery is visible in the trace.

## TrueForge capabilities used

| Capability | How ResolveAI uses it |
|---|---|
| **Tool Approval** (compulsory) | Refunds/cancellations pause for a human decision; amount is editable at the gate |
| **Guardrails** | Refund caps per ticket class, duplicate-refund checks, supervisor threshold |
| **Observability** | Every reasoning step and MCP tool call traced — full audit trail |
| **Memory** | Customer history and past tickets recalled per run (repeat-issue detection) |
| **Sub-agents** | Billing verification and policy checks run as parallel sub-agents |
| **Skills** | Refund policy, apology tone and escalation playbook as versioned Skills |

## Architecture

```
Interface (support console / chat)
        │
TrueForge harness  ── Tool Approval · Guardrails · Tracing · Memory
        │
LLM agent (diagnose → plan → propose)
        │
MCP tools & Skills ── orders-mcp · billing-mcp · notify-mcp · refund-policy Skill
        │
Restaurant systems ── ordering app · POS · payment gateway · delivery tracking
```

## This prototype (V2)

**Live demo:** https://resolveai-hazel.vercel.app (no login needed)

A single static page (`index.html`, no build step) simulating the full agent run with mock
restaurant data — pick a ticket, run the agent, and approve (or reject/edit) the refund at the
Tool Approval gate. No real payments are processed.

V2 features:

- **12 ticket scenarios** — wrong/missing items, double charge, allergy safety, coupon fraud,
  VIP repeat failure, GST billing mismatch, app-crash orphaned payment and more, with
  category/priority filters.
- **Smarter brain** — sentiment + urgency scoring from each complaint, confidence meter, and a
  step-by-step root-cause reasoning stream during diagnosis.
- **Live chat** — ask ResolveAI about the selected ticket (summary, why this amount, policy,
  draft customer reply).
- **Open-source model in the browser** — one click lazy-loads
  [SmolLM2-360M-Instruct](https://huggingface.co/HuggingFaceTB/SmolLM2-360M-Instruct)
  (Apache-2.0) via Transformers.js; chat answers then come from the real model, grounded in
  ticket context. No API keys, no server. Falls back to the built-in simulated brain if the
  model cannot load.
- **Analytics dashboard** — refunds by category, resolution-time trend vs the 14-minute manual
  baseline, approval outcomes; updates live as you approve/edit/reject.
- **MCP tool-call log + architecture overview** on the page.

### Security notes

- No API keys, tokens or secrets anywhere in the code; the model runs fully client-side.
- All user/model text rendered in chat is HTML-escaped (XSS-safe); no `eval`, no inline
  event handlers with user data.
- Only external resource is the Transformers.js CDN (jsDelivr) plus model weights from
  Hugging Face, loaded only after the user clicks "Load open-source model".
- Live deployment serves security headers: `X-Frame-Options: DENY` (clickjacking),
  `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`,
  `Permissions-Policy: camera/microphone/geolocation off`, plus HSTS (see `vercel.json`).
- Attack-tested 2026-12-12: chat XSS escaped, refund amount clamped to policy cap,
  prompt injection cannot reach tools (chat has no execution access), no secrets in code.
  Known demo limit: the approval gate is client-side in this prototype; the Round 2 build
  enforces it server-side in the TrueForge harness.
- All data is synthetic; no real customer, order or payment data.

### Run locally

```bash
# any static server works, e.g.
npx serve .
# or simply open index.html in a browser
```

### Deploy

Static site — deploys on Vercel (or any static host) as-is, no configuration needed.

## Team Breaking Loop

- **Sidharth D** — team lead
- Navaneeth Krishna
- Irfan Nizar
- Sangeeth S

All four members are from **College of Engineering, Attingal (CEAL)**.
