---
name: client-portal
description: Notion client portal builder that creates a complete project hub directly in Notion — with timelines, checklists, and a deliverables repository — by asking a few onboarding questions. Use when someone says "create a client portal", "set up a Notion workspace for a client", "build a client hub in Notion", "onboard a new client in Notion", or "I just signed a client and need to set up their project space".
---

# Client Portal Generator (Velocity Method)

Daniel Bustamante's system for generating a complete Notion client portal — timelines, checklists, deliverables repo — in minutes, not hours. No copy-paste required.

---

## Step 1: Collect Project Info

Ask these questions ONE AT A TIME:

**Q1: Client name and project name?**
"What's the client's name and what should we call this project?"

**Q2: What service are you delivering?**
"What are you doing for them? (e.g., email ghostwriting retainer, lead magnet creation, full newsletter management, social media content, etc.)"

**Q3: What are the core deliverables?**
"List the specific things you're delivering — be as specific as you can. Example: '4 LinkedIn posts/week, 1 newsletter/week, monthly strategy call.'"

**Q4: Project start date and end date (or ongoing)?**
"When does this start? Is it a fixed-term project or ongoing retainer?"

**Q5: What phases does this project have?**
"Does the project have distinct phases? Or is it a repeating monthly cycle?"
Examples:
- "Onboarding → Execution → Review"
- "Month 1: Ramp / Month 2+: Full Production"
- "Discovery → Strategy → Build → Launch → Optimize"

**Q6: Key milestones or deadlines?**
"Are there any hard deadlines — launch dates, campaign dates, events — the client is working toward?"

**Q7: Who are the key contacts?**
"Who from the client's side is the main point of contact? Any others involved in approvals?"

**Q8: What's the feedback/approval workflow?**
"How does the approval process work? (Client reviews in Notion, via email, Slack, etc.) How many rounds?"

---

## Step 2: Build the Notion Portal

Use the Notion MCP tools to create the full portal. The portal lives as a new page in the user's Notion workspace.

### Portal Structure

Create a top-level page titled: **"[CLIENT NAME] — Project Hub"**

Inside, build the following sections:

---

### Section 1: Project Overview (page)

A simple page with:
- **Client:** [Name]
- **Project:** [Name]
- **Service:** [Service type]
- **Start date:** [Date]
- **End date / Term:** [Date or "Ongoing retainer"]
- **Main contact:** [Name + role]
- **Status:** Active

And a brief "Project at a Glance" paragraph:
> [2-3 sentences summarizing what this engagement is, what success looks like, and the key deliverable cadence]

---

### Section 2: Timeline & Milestones (database)

Create an inline database with:
- **Milestone name** (title)
- **Phase** (select: Onboarding / Execution / Review / Launch / Other)
- **Due date** (date)
- **Status** (select: Upcoming / In Progress / Complete / Blocked)
- **Owner** (text: Agency or Client)
- **Notes** (text)

Pre-populate with:
- Kickoff call
- Onboarding questionnaire due
- First draft delivery
- First approval deadline
- [Any hard deadlines they mentioned]
- Monthly review call (if retainer)

---

### Section 3: Content Calendar / Delivery Tracker (database)

Create an inline database tracking each deliverable instance:
- **Deliverable** (title — e.g., "LinkedIn Post #1", "Newsletter Issue 03")
- **Type** (select: LinkedIn post / Newsletter / Email / Social / Other)
- **Due to agency** (date)
- **Due to client** (date)
- **Status** (select: Not started / In progress / Draft ready / In review / Approved / Published)
- **Link/File** (URL — where the draft lives)
- **Notes** (text)

Pre-populate with the first 4 weeks of deliverables based on the cadence they described.

---

### Section 4: Onboarding Checklist (page with checklist blocks)

A checklist page with all required onboarding steps:

**Agency to complete:**
- [ ] Send welcome email + portal link
- [ ] Schedule kickoff call
- [ ] Assign writer
- [ ] Share writer brief with assigned writer
- [ ] Set up content calendar for first month

**Client to complete:**
- [ ] Fill out onboarding questionnaire
- [ ] Share brand guidelines or style guide
- [ ] Provide 3–5 examples of content they love
- [ ] Confirm approval process and response time
- [ ] Share access to any needed platforms (LinkedIn, email tool, etc.)

**Kickoff call agenda:**
- [ ] Review project goals and success metrics
- [ ] Walk through content calendar structure
- [ ] Confirm voice, tone, and topics
- [ ] Confirm feedback workflow
- [ ] Answer open questions

---

### Section 5: Deliverables Repository (page)

A page with a toggle/folder structure for organized file storage:

```
📁 Deliverables Repository

  ▶ LinkedIn Posts
  ▶ Newsletter Issues
  ▶ Email Campaigns
  ▶ Strategy Documents
  ▶ Brand Assets (shared by client)
  ▶ Approved Finals
```

Each toggle can hold Notion sub-pages or linked files as the project progresses.

---

### Section 6: Notes & Communication Log (page)

A running log page with sections:
- **Kickoff notes**
- **Strategy call notes**
- **Client feedback log** (dates + what was said)
- **Open questions**

---

### Section 7: Contract & Billing (page)

A simple page with:
- Contract status: [Signed / Pending]
- Monthly invoice amount: $[amount]
- Billing date: [Day of month]
- Payment method: [Wire / Stripe / etc.]
- Notes

---

## Step 3: Send the Welcome Message

After building the portal, generate a welcome message to share with the client:

```
Hi [Client Name]!

So excited to officially kick things off. 🙌

I've set up your project hub in Notion — this is where everything will live throughout our engagement:

👉 [Portal link]

Inside you'll find:
- Your project timeline and milestones
- The content calendar (first 4 weeks are already mapped out)
- An onboarding checklist for both of us
- A repository where all final deliverables will be stored

**Your first action:** Please complete the onboarding checklist items on your side — especially sharing brand guidelines and content examples. This helps us hit the ground running.

Our kickoff call is scheduled for [date/time]. I'll send the calendar invite shortly.

Any questions before then, just reply here or ping me on [Slack/email].

Looking forward to it!

— [Your name]
```

---

## Implementation Notes

When building the portal using Notion MCP tools:
1. Create the top-level page first, then add sub-pages
2. Create databases as inline databases within their parent pages (not standalone)
3. Pre-populate the databases with real rows based on what the user told you
4. Use the `notion-create-pages` tool for pages and `notion-create-database` for the tracker tables
5. If the user has an existing client folder in Notion, ask where they want the portal nested

---

## Guidelines

- Build the portal for real using Notion MCP — don't just output a template
- Pre-populate with actual data from the intake questions, not placeholder text
- The content calendar should have real dates and real deliverable names
- If the user is unsure about phases, default to: Onboarding (Week 1) → Execution (Week 2+) → Monthly Review
- Offer to duplicate this portal for future clients with one command
