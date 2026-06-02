# Customer Account Info Page
### A product wireframe by Umair Zia

**Live prototype →** [meteor-chew-11370727.figma.site](https://meteor-chew-11370727.figma.site/)

---

## The Problem

Account managers working with large B2B client bases spend a significant portion of their day hunting for context before they can act. Before a renewal call, a support escalation, or an upsell conversation, they need to answer the same set of questions:

- How long has this customer been with us?
- What do they typically spend, and has that changed?
- What products do they actually use?
- Are they at risk — or are they ready to grow?

In most operational environments, answering these questions means switching between three or four systems, exporting data, and assembling a picture manually. By the time you have context, the moment has passed.

This project explores what it looks like to surface that intelligence in a single, decision-ready view.

---

## The Solution

A consolidated **Customer Account Info Page** that gives account managers, client success teams, and clinic coordinators instant access to the metrics that drive their most important conversations.

The dashboard surfaces:

| Metric | Why it matters |
|---|---|
| **Average invoice amount** | Establishes spending baseline; flags anomalies |
| **Customer tenure** | Signals relationship depth and renewal sensitivity |
| **Total revenue (lifetime)** | Prioritises which accounts deserve proactive attention |
| **Popular products / services** | Reveals usage patterns and adoption gaps |
| **Upsell potential score** | Flags accounts ready for expansion before renewal |

---

## Who This Is For

**Primary user:** Account Manager / Client Success Manager
**Secondary user:** Operations Lead reviewing account health across a portfolio

This design was built for environments where users manage 50–150+ accounts simultaneously and need to make fast, confident decisions without context-switching between tools — a need that applies equally in commercial B2B operations and in healthcare clinic management platforms.

---

## Product Thinking

### User Story

> *As an account manager, I want a single view of a customer's financial history, product usage, and growth potential, so that I can walk into any client interaction fully prepared — without spending time assembling data from multiple systems.*

### Acceptance Criteria

- [ ] Page loads account data for any selected client within 2 seconds
- [ ] Average invoice, tenure, and lifetime revenue are visible without scrolling
- [ ] Popular products are ranked by usage frequency, not alphabetically
- [ ] Upsell potential is derived from a defined scoring model (usage depth + spend trajectory + tenure), not manually entered
- [ ] Empty states are handled gracefully for new accounts with limited history
- [ ] All metrics update in real time when the selected account changes

### Key Design Decisions

**Why a dashboard rather than a report?**
Reports are pulled on demand and read linearly. A dashboard is ambient — it's open during a call, referenced mid-conversation, and scanned rather than read. The layout prioritises the highest-signal metrics at the top and supports fast visual parsing.

**Why include upsell potential?**
Most account tools surface historical data but leave the interpretation to the user. Surfacing a derived upsell signal moves the tool from descriptive (what happened) to prescriptive (what to do next) — which is where real operational value lives.

---

## Relevance to Healthcare Workflow Tools

The same design pattern applies directly to clinical operations platforms. A clinic coordinator managing multiple practitioners needs the same thing an account manager does: a single, contextual view that answers *"what do I need to know about this account right now?"*

In a healthcare context, the fields change (patient volume, billing status, appointment utilisation, outstanding documentation) — but the product problem is identical: consolidate fragmented data into a decision-ready interface that reduces cognitive load and response time.

This is the category of problem that Canadian Health Systems Inc. solves. This wireframe is an attempt to think through that problem from first principles.

---

## Tools Used

- **Figma** — UI design and interactive prototype
- **Figma Sites** — Prototype hosting

---

## About the Author

I'm a business analyst and data professional based in Toronto with experience in workflow redesign, stakeholder requirements gathering, and data validation across healthcare and commercial environments. This project was built to develop practical Figma fluency and to explore product thinking in a domain I know well.

→ [linkedin.com/in/UmairZia777](https://linkedin.com/in/UmairZia777)
→ umairzia71@gmail.com
