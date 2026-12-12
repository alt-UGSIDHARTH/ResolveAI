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

## This prototype

A single static page (`index.html`, no build step) simulating the full agent run with mock
restaurant data — pick a ticket, run the agent, and approve (or reject/edit) the refund at the
Tool Approval gate. Dashboard stats, a live MCP tool-call log, and the architecture overview are
all on the page. No real payments are processed.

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
