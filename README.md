# Support Triage & Escalation Agent (`SKILL.md` + Human-in-the-Loop)

An AI-assisted **Customer Support & Ticket Triage** workflow built with a structured `SKILL.md` instruction set, SLA priority matrix, macro reply templates, and a **mandatory human approval gate** before any customer message or refund is sent.

Designed for **Customer Support**, **Product Operations**, **Billing Support**, and **Trust & Safety** teams.

---

## Repository Structure

```text
support-triage-agent/
├── .agents/skills/support-ticket-triage/
│   └── SKILL.md                  # Agent triage SOP, SLA rules, & human approval gate
├── data/
│   └── sample_tickets.md         # Sample incoming customer tickets (Billing, Access, Bug)
├── templates/
│   └── response_macros.md        # Reusable empathetic reply templates
└── outputs/
    └── triage_summary_report.md  # Example output showing prioritized tickets & drafts
```

## How the Workflow Works
1. **Ingest Ticket:** Reads customer message, account tier, and timestamps.
2. **Classify & Prioritize:** Assigns Category (`Billing`, `Account Access`, `Bug/Outage`, `Feature Request`) and SLA Priority (`P1`–`P4`).
3. **Verify Policy:** Checks refund/escalation rules before proposing an action.
4. **Human Approval Loop:** Drafts the customer reply and internal escalation note, then **pauses for human sign-off** before sending or issuing credits.

---

## Author
**Suraj Takkallapelly** — B.Tech IT (2027), Anurag University  
Operations & Cloud Support Candidate | [LinkedIn](https://www.linkedin.com/in/ACoAAGqT1bsBGfH_ao3BLfmz7QPEV2kShxFqBO0)
