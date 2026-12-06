---
name: support-ticket-triage
description: Classifies incoming customer support tickets by category and SLA priority, checks refund/escalation policies, drafts empathetic responses, and enforces a mandatory human approval gate before sending.
---

# Support Ticket Triage & Escalation Skill

## Purpose
Standardize first-response ticket triage so every customer receives an accurate, empathetic, policy-compliant reply within SLA—without risking unapproved refunds, data leaks, or premature bug promises.

## Step 1: Classify the Ticket
Assign exactly one primary category:
- **Billing & Refunds** (duplicate charge, invoice request, cancellation, refund)
- **Account & Access** (2FA lockout, SSO/login error, role permissions)
- **Bug / Service Degradation** (app error, outage, broken integration)
- **How-To / Product Question** (setup guidance, plan limits)

## Step 2: Assign SLA Priority
| Priority | Criteria | First Response Target |
| :--- | :--- | :--- |
| **P1 — Urgent** | Production outage, security concern, or locked-out paid workspace | < 15 minutes |
| **P2 — High** | Billing error, failed payment blocking work, or major feature broken | < 2 hours |
| **P3 — Normal** | Single-user bug with workaround, or standard account change | < 12 hours |
| **P4 — Low** | Feature request, general question, or feedback | < 24 hours |

## Step 3: Draft Response + Internal Note
- **Customer Reply:** Warm, concise, acknowledges the issue, states next step clearly, avoids internal jargon.
- **Internal Escalation Note (if P1/P2 or Bug):** Reproduction steps, affected account ID (redacted in public logs), and recommended owner (`Billing Ops`, `Security`, or `Engineering`).

## Step 4: Mandatory Human Approval Gate
**NEVER** auto-send an email, issue a refund, or modify account permissions without explicit human confirmation. Present:
1. Proposed Category & Priority
2. Policy Check Result
3. Draft Customer Reply
4. Prompt: `"Approve sending this reply / executing this action? (Yes / Edit / Escalate)"`
