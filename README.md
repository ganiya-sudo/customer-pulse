# Customer Pulse

**A Customer Experience & Support Operations Pulse Dashboard**  
Built to showcase how a Customer Experience Specialist thinks about support health, escalation risk, and systemic patterns—not just closing tickets.

🔗 **Live Demo:** [getcustomerpulse.lovable.app](https://getcustomerpulse.lovable.app)


<p align="center">
  <img src="assets/customer-pulse-banner.png" alt="Customer Pulse Banner" width="100%" />
</p>

<h1 align="center">Customer Pulse</h1>

<p align="center">
  <strong>A Customer Experience & Support Operations Pulse Dashboard</strong><br/>
  <a href="https://getcustomerpulse.lovable.app"><img src="https://img.shields.io/badge/Live%20Demo-getcustomerpulse.lovable.app-blue?style=for-the-badge" /></a>
  <a href="https://github.com/ganiya-sudo/customer-pulse"><img src="https://img.shields.io/badge/GitHub-Repo-black?style=for-the-badge&logo=github" /></a>
</p>


---

## The Problem

Most support dashboards show ticket counts and statuses. They do not show whether customers are actually happy, frustrated, or at risk of churning.

A queue of 40 "Open" tickets looks the same whether every customer is calm or every customer is about to escalate.

**Customer Pulse** flips the lens: it surfaces **customer confidence**, **escalation risk**, and **recurring patterns** so support teams can act proactively instead of reactively.

---

### Pulse Dashboard
![Pulse Dashboard](<img width="865" height="439" alt="image" src="https://github.com/user-attachments/assets/f09bf432-389e-471a-b9fd-4e4687dfb214" />
)

### Escalation Note Builder
![Escalation Builder](<img width="863" height="434" alt="image" src="https://github.com/user-attachments/assets/0faddf9e-f1e3-405c-9b20-d914e768f9e5" />
)

### Customer Health Panel
![Customer Health Panel](<img width="863" height="467" alt="image" src="https://github.com/user-attachments/assets/fc6d1908-cdc5-4cdc-a870-6afb829cbaf5" />
)

### Pattern Spotter
![Pattern Spotter] (<img width="861" height="473" alt="image" src="https://github.com/user-attachments/assets/91e5a74b-df95-45e7-a7c8-658dc1ce9b87" />
)

---

## What I Built

### 1. Customer Pulse Dashboard
- **Customer Confidence Score (0–100):** Blended signal from sentiment mix, reopen rate, and time to first response.
- **Open Tickets:** With visibility into tickets past their response target.
- **High Escalation Risk:** Clickable metric that filters directly to high-risk conversations.
- **Prioritized Queue:** Tickets sorted by risk → sentiment → age, not just timestamp.
- **Filters:** Sentiment, escalation risk, status, and search.

### 2. Escalation Note Builder
A structured form based on the 5-part escalation framework:
1. Impact
2. What I Checked
3. Evidence
4. Expected vs Actual
5. The Ask

Includes a live formatted preview, completeness indicator, copy button, and saved notes that mark the ticket as **Escalated**.

### 3. Pattern Spotter
Groups recurring ticket themes (e.g., **API 401 Error**, **Proration Confusion**, **Failed Payment**, **Invoice Mismatch**) with:
- Ticket counts
- Week-over-week trend
- Affected customers
- Dominant sentiment
- **"Suggest Help Article"** with pre-written title, outline, and the tickets it would deflect

### 4. Customer Health Panel
Clicking any ticket opens a side panel showing:
- Company, plan, MRR, renewal date, health score
- Risk factors (e.g., *"3 tickets in 14 days"*, *"Failed payment twice"*)
- History timeline of tickets, billing events, and notes
- Pre-written suggested reply with copy + shortcut to escalate

---

## Sample Data & Scope

- 12 B2B SaaS customers
- 40 sample support/billing tickets
- 6 recurring patterns
- Saved sample data (status changes and escalation notes persist)
- Reset button restores original state
- No sign-in: anyone with the link can view and test the app
- Database security rules configured so visitors cannot bypass the UI to edit data directly

---

## Why This Matters for CX & Support Roles

This project reflects how I approach customer experience:

- **Sentiment matters as much as status.** A frustrated customer with a pending ticket is more urgent than a calm customer with the same status.
- **Escalations should be structured.** Engineering should never receive a vague "it's broken" note.
- **Patterns are more valuable than tickets.** If 8 customers hit the same 401 error, the fix is documentation or a product change—not 8 separate replies.
- **Clarity scales.** Clear notes, clear risk signals, and clear next steps reduce resolution time and protect customer trust.

---

## Built With

- **Lovable** (AI-assisted full-stack app builder)
- **Lovable Cloud / PostgreSQL** (saved sample data + access rules)
- **React / TypeScript** frontend
- **Unit tests** for priority scoring, Confidence Score, and escalation summary formatting

---

**Scope Note:**
Built as a focused proof-of-concept with saved sample data to demonstrate Customer Experience workflows.
It is not intended for production customer data, but the architecture is ready and available for customization or scaling for real teams upon request.
