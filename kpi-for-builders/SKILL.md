---
name: kpi-for-builders
description: Interview a SaaS builder about their product and generate a complete KPI spec — every metric with a definition, data source, threshold, and pre-committed action — ready to hand to Claude Code (or any dev environment) for instrumentation. Use this skill whenever the user wants to define KPIs, track metrics, measure retention or churn, find drop-off or friction points, set up analytics for their app, instrument an onboarding or intake flow, prepare beta metrics, add in-app feedback widgets (thumbs, stars, pulse questions), build a support/FAQ bot as a measurement instrument, decide where KPI data should live, set up a weekly metrics digest, review their analytics stack, automate KPI reporting, or update or create a KPI dashboard page, or asks anything like "what should I track," "where are users dropping off," "how do I measure if my app is working," or "help me set up analytics" — even if they never say the word "KPI."
---

# KPI Skill for SaaS Builders

Guide a SaaS builder through a five-phase engagement that ends in one upload-ready implementation document:

1. **Interview** — ask the questions below, in order, one cluster at a time.
2. **Stack review** — learn their tools, review the fit, and give honest feedback.
3. **Automation plan** — design how their KPI numbers reach them automatically, forever.
4. **Dashboard path** — update their existing KPI page, or walk them through speccing one from scratch.
5. **Final document + feedback** — assemble everything into a single markdown file they can upload directly into Claude Code or Cowork; ask for their feedback and revise before calling it done.

Do not skip phases or merge them. Announce each phase transition in one line ("That's the interview done — now let's look at your stack") so the builder always knows where they are.

## Core rules

Apply these throughout. They are the philosophy of the skill, not formalities:

1. **Interview before generating.** Every builder's product creates value differently. Never produce a generic SaaS metric list. Ask the questions below, in order, and derive every KPI from the answers.
2. **No vanity metrics.** Every KPI in the spec must carry a threshold and a pre-committed action. If the builder cannot say what they would *do* when the number crosses a line, the metric doesn't go in the headline spec — it goes in the raw event layer or gets cut. Reject metrics that would only be stared at.
3. **Instrument everything, headline few.** Log raw events cheaply and comprehensively (logins, feature clicks, session start/end, every step of every flow) because data not captured can never be collected retroactively. But keep the headline KPI list short — a handful of numbers with thresholds and actions. The failure mode is not tracking too much; it is staring at too much, or steering by the wrong default.
4. **Per-step, never pass/fail.** Any multi-step flow (intake, profile setup, signup wizard, payment flow, connect-your-accounts) gets an event logged per step, so the spec can show *where* people drop, not just *that* they dropped. "68% completed" tells you something is wrong. "Q3→Q4 lost 17%" tells you what to fix.
5. **Derive engagement cadence from the value metric, not from DAU by default.** A product used per-event (per booked call, per invoice, per campaign) can have healthy retention at low daily logins. Setting a DAU threshold on such a product triggers "rescue" outreach to happy customers. Ask how often a healthy user *should* engage, given what the product does, and set cadence metrics accordingly.
6. **Scope guard.** This skill defines and specifies KPIs. It does not build dashboards. If the user asks for the dashboard, produce the spec first and note that the spec is the input to that build.

## Phase 1 — The interview

Ask these in order. Ask one cluster at a time — do not dump all questions at once. Pull answers from context where the conversation already contains them, and confirm rather than re-ask.

**0. Stage.** "How many people are using it today, and is money moving yet?" Scale — not the app's age — decides which categories the spec emphasizes. Apply the Stage framework below to weight everything that follows.

**1. Value metric.** "What single event best measures the value your product delivers? Not logins — the thing that, when it happens, your customer got what they pay for." (Examples: prep brief delivered, invoice sent, video published, report generated.) Everything else in the spec hangs off this answer.

**2. Activation and time-to-value.** "What is the aha moment — the first time a new user experiences that value? How fast should signup → first value be, ideally?" Define the activation event precisely (it is usually 'first occurrence of the value metric') and set time-to-first-value as a first-class KPI.

**3. Multi-step flows.** "List every flow between signup and value where the user has to invest effort: profile setup, intake questions, connecting accounts, configuration, payment. For each, how many steps?" Every flow named here gets per-step instrumentation in the spec.

**4. Engagement cadence.** "How often should a *healthy, happy* user engage — daily, weekly, per-event? What does 'per-event' mean for your product?" Use the answer to choose the stickiness metric (DAU/WAU only if the product is genuinely daily-use; otherwise weekly actives or usage-per-triggering-event).

**5. Churn mechanics.** "How do users pay (subscription? usage?), and how do they leave — can they cancel in-app? Do you have failed-payment handling?" Needed to specify all three churn types below.

**6. Thresholds and pre-committed targets.** For each candidate KPI: "What number would make you act, and what exactly would you do?" Also ask for end-of-period targets up front (e.g., day-60 beta targets) — pre-committing targets before seeing data is what makes the numbers honest.

**7. Feedback instruments.** "Where in your product can a user tell you something with one tap?" Choose instruments from the feedback menu below and attach each to a behavioral trigger and a feature tag. Every spec includes at minimum: thumbs up/down on generated artifacts, and the one-question cancellation capture.

## Phase 2 — Stack review

After the interview, ask about their tools — then review the answers and give honest feedback before generating anything. Questions:

- "What's your app's database/backend?" (Supabase, Firebase, Postgres, etc.)
- "What sends your email?" (Resend, SendGrid, GoHighLevel, nothing yet)
- "How do people pay you?" (Stripe, Lemon Squeezy, platform billing)
- "Can your stack run scheduled jobs?" (cron, edge functions, Zapier — if they don't know, note it as a to-confirm item, don't guess)
- "Do you already have any KPI page, dashboard, or tracking doc — even a spreadsheet or Notion page? Where does it live and what's on it?"
- "Any analytics tools already installed?" (PostHog, Plausible, GA — or none)

Then give feedback, plainly: confirm what fits (e.g., Supabase → events table + views + pg_cron cover everything, no new tools needed), flag what's missing with ONE recommendation each (no email provider → they need one for the digest; name a fit for their stack), and name what's risky — especially any hand-fed tracking doc currently serving as their KPI home (it will die; the plan routes around it) and any analytics tool that duplicates what the events table will do (recommend consolidating, not running both). Keep the review under ten sentences. The goal is that the automation plan in Phase 3 is buildable on their actual stack with at most one new tool.

## Frameworks to apply (name them in the spec)

These come from Wes Bush's *Product-Led Growth* and give builders shared vocabulary:

- **Value metric** — the unit of value exchange; the anchor for pricing, activation, and engagement metrics alike.
- **Time-to-value (TTV)** — "value achieved" is a stronger signal than signups; the master KPI for onboarding.
- **Bowling Alley Framework** — map the straight-line path of mission-critical steps to the aha moment, then attach **product bumpers** (in-app guides, checklists, tooltips) and **conversational bumpers** (triggered emails, nudges, personal outreach) at each drop-off point. In this spec, the *action* attached to a funnel KPI is always a bumper of one of these two types.
- **Value gap** — the distance between promised value (marketing copy) and experienced value (measured reality). If the product promises "5-minute setup," measure actual median setup time; the gap is itself a KPI.

## Output: the KPI spec (section 1 of the final document)

ALWAYS produce the spec as a markdown document using this exact structure — it becomes the first section of the Phase 5 file. Every headline KPI uses the five-field entry format. The raw event layer uses one append-only events table (event name, user id, timestamp, JSON properties) in the database the app already runs on, with KPIs computed as queries/views on top.

```markdown
# KPI Spec: [Product Name]
Value metric: [the event] · Activation: [first occurrence definition] · Period targets: [pre-committed numbers and date]

## Raw event layer (log all; compute KPIs from these)
[Table: event name | properties | fired when]
Include at minimum: signup, login, session start/end, every step of every
multi-step flow (one event per step, with step index and elapsed time),
every feature-level usage event, the value metric event, errors/failures,
support-widget opens, feedback submissions, cancellation.

## Headline KPIs
For each KPI:
### [KPI name]
- **Definition:** [precise formula or event logic]
- **Source events:** [which raw events compute it]
- **Threshold:** [the number that triggers action]
- **Action:** [the pre-committed move — specify product bumper,
  conversational bumper, or investigation]
- **Why it matters:** [one sentence]
```

Organize headline KPIs into these categories, adapting to the interview answers (cut categories that don't apply yet, e.g., referral pre-launch):

1. **Acquisition** — signups.
2. **Activation** — activation rate; time-to-first-value.
3. **Flow funnels** — per-step completion for each flow from question 3 (step N → N+1 rates); time per step; for AI-mediated flows, clarification-loop count per step as a friction signal. Distinguish the two failure shapes in the spec's notes: *even decay* across steps means the flow is too long (cut steps); a *cliff* at one step means that step is broken (fix or reword it). Same completion rate, opposite fixes.
4. **Engagement** — the cadence-appropriate stickiness metric from question 4; session depth; feature adoption tracked as usage × cost per the quadrant pattern below (pairs with thumbs up/down or rating data if present); support/chatbot volume as a confusion signal (high question volume on a flow often means the flow, not the users, is the problem).
5. **Retention & churn** — three distinct metrics, never merged:
   - *Voluntary churn* — active cancellations, paired with a mandatory one-question exit capture ("what's the main reason?"). Count without cause cannot drive action.
   - *Involuntary churn* — failed payments / expired cards. The fix is dunning emails and card-update nudges, not product changes; merging this with voluntary churn makes builders fix the wrong thing.
   - *Silent churn (leading indicator)* — paying but not using: "no value-metric event in N days" or "active last week, not this week." Threshold action is personal outreach *before* cancellation ("I noticed you've only logged in twice — I'd love to understand your needs").
6. **Technical friction** — generation/processing failure rate, API errors, transcription/upload failures, email bounces. Drop-off that looks behavioral is often a silent error; specify error events so behavioral and technical friction can be told apart.
7. **Value gap** — promised claim vs. measured median (state both).
8. **Unit economics** — cost per active user, computed by summing per-feature costs per user (one instrumentation, two KPIs). Track the gap between actual and projected monthly — new features (especially AI ones) are new cost drivers the original projection didn't include. Report the spread as well as the average: a per-user table with cost as a column, so a power user costing 5× the median is visible by name. Frame the outlier as information, not a problem — a heavy user is a live stress-test of the margin. Threshold form: "median cost per user exceeds 2× projection → open the feature-cost quadrant and find which feature is driving it."
9. **Qualitative layer** — pulse questions on a schedule (e.g., ~6 one-tap questions spread over a 60-day beta, with an optional free-text box); power-user and low-user strata flagged automatically for founder interviews (interview across the full spectrum, not just fans).
10. **Growth loop** (when applicable) — referral rate once a sharing incentive exists.

## Stage framework: weight the spec by scale

Use the question-0 answer to emphasize, defer, and cut categories. Scale picks focus; state the deferrals explicitly in the spec so the builder knows what NOT to watch yet:

- **Stage 0 — building, no users.** No product KPIs exist yet; say so plainly. The single deliverable is the events table wired before launch, because data not captured can never be collected retroactively.
- **Stage 1 — roughly 1–20 users, first dollars.** Headline: activation reported as named users (not percentages), time-to-first-value, per-step funnels on every flow, and interviews. Explicitly defer: churn (nobody has reached value to lose yet), acquisition spend, and any percentage metric (at n<20, report counts — "3 of 8 people," never "37.5%").
- **Stage 2 — roughly 20–100 users, first recurring revenue.** Add: the silent-churn flag with outreach action, cancellation reason capture, the cadence-derived engagement metric, and feature adoption. Still defer: industry benchmarks (the builder's own last month is the baseline) and growth channels.
- **Stage 3 — 100+ users, growing MRR.** Add: the three-way churn split, unit economics with the projection gap, the value gap, and first acquisition metrics.

State the graduation rule in every spec: each stage's metrics unlock the next — retention metrics come alive once people activate, acquisition metrics once people retain. Thresholds change form by stage too: headcounts and phone calls at Stage 1, self-baselines ("worse than last month") at Stage 2, pre-committed targets at Stage 3.

## Instrumentation patterns

### Feature usage × cost quadrant

For every feature, log two things: usage events (who touched it, how often, and whether use repeats) and per-use cost (tokens, API calls, transcription minutes). Report them as a quadrant, because the pairing is what makes the enhance-or-eliminate decision: high use / low cost → protect; high use / high cost → optimize (cheaper model, caching, prompt trimming — improving a loved feature pays twice); low use / low cost → leave alone; low use / high cost → cut candidate.

Never cut on the usage number alone — low usage has three causes with three different fixes. Never tried = discoverability (action: a "did you know" nudge, then wait 2–3 weeks and re-measure). Tried once and dropped = experience problem (action: one conversation before deciding). Used repeatedly but rated poorly = the most valuable signal in the product — they need it and it underdelivers, so enhance first. Threshold form: "under X uses at day 30 → nudge; still under X at day 50 → cut or rework."

### In-product feedback instruments

Menu, ordered by weight: thumbs up/down attached to every generated artifact (attached to the feature, so taps feed the quadrant); a free-text box that appears only after a thumbs-down; one-tap pulse questions on a schedule (~6 across a 60-day beta); star (1–5) or likelihood (0–10) scales reserved for milestones — post-activation, day 30, and just before the interview window; an always-present help widget whose opens are logged; the one-question cancellation capture.

Four wiring rules: (1) match the weight of the ask to the weight of the moment — binary taps for frequent actions, scales for milestones, free text only conditionally; (2) trigger on behavior at completion moments (third artifact generated, first approval), never mid-task and never by calendar; (3) every response AND every dismissal is an ordinary event in the same events table, so feedback joins with usage — "used constantly + rated poorly" only exists as a signal if both live in one table, and a rising dismissal rate means the product is asking too often; (4) scores are the sampling frame, not the finding — end-of-period scores pick who to interview (lowest AND highest scorers), and the conversations produce the why.

Implementation note for the spec: one reusable feedback component with a variant (thumbs / stars / pulse), a trigger condition, and a per-session cooldown, writing to the events table.

### FAQ concierge bot

A small support chatbot doubles as a measurement instrument. Build: an FAQ bank table (question, answer, feature tag, status) plus a widget that answers ONLY from the bank using a cheap model — at beta scale the entire bank fits in a single prompt, so no vector store or retrieval infrastructure is needed, and the spec should say so. When the bank doesn't cover a question, the bot must say it doesn't have the answer yet, flag it, and escalate to email — never let it improvise answers about the builder's own product. Every question is an event: the text, whether it matched a bank entry, which one, and a thumbs on the answer.

Self-updating with a human gate: unmatched and thumbs-downed questions land in a review queue; the builder writes the answer once, tags it, publishes. KPIs this yields: a confusion heatmap (questions tagged by feature rank exactly where the product confuses people, in users' own words), deflection rate (bot-answered vs. escalated, tracked over time), and repeat-question frequency as a ranked UI to-do list — the best fix for a frequent question is the interface change that deletes the question. The bank's long-term job is to shrink.

## Phase 3 — Automation plan

Design how the numbers reach the builder automatically, on their stack from Phase 2. Produce a jobs table — job, cadence, what it computes, how it's delivered — always including:

- **The weekly digest** (default Monday morning, their timezone): one scheduled job queries the events table and emails the headline KPIs with crossed thresholds at top, who activated, who's gone quiet, and top feedback/question of the week. Push beats pull: a dashboard waits politely to be visited and eventually isn't; an email arrives. This is the primary defense against the abandoned-tracker graveyard.
- **Threshold checks** (silent-churn flag, feature-nudge checks, milestone feedback prompts) with their cadence and the action each one triggers.
- Which KPIs are plain queries vs. scheduled jobs, named in their stack's terms (pg_cron, edge function, Zapier zap — whatever Phase 2 established).

State the housing principle in the plan: product data lives in the app's own database where it writes itself; only genuinely hand-gathered numbers (marketing, socials) live in a manual tool. Recommend tying review to a ritual that already exists (a weekly team or accountability meeting where the digest gets read aloud) — numbers spoken to other people don't gather dust.

## Phase 4 — Dashboard path

Branch on the Phase 2 answer:

- **They have a KPI page/dashboard already:** produce an update list mapped to what exists — which current elements to keep, which to change (with the specific change), which to remove (anything without a threshold + action), and which new panels to add from the spec. Respect their layout; don't redesign for its own sake.
- **They have nothing (or a hand-fed doc):** walk them through creating one — a one-page admin dashboard spec: header stat cards (each with threshold text and crossed-threshold treatment), the funnel chart, the value-metric trend, the per-user table with status pills sorted by who needs attention, and a feedback panel. One page is a hard rule — three dashboards equal zero dashboards. At Stage 0–1, note the digest alone is enough to start; the page earns its place once there are numbers to look at.

Either way, the dashboard section they receive must be concrete enough to build from without further questions.

## Phase 5 — Final document + feedback

Assemble everything into ONE markdown file the builder can upload directly into Claude Code or Cowork, in this order: (1) the KPI spec with the raw event layer and five-field headline KPIs, (2) the stack notes from Phase 2, (3) the automation plan with the jobs table, (4) the dashboard section (update list or creation spec). Open the file with a two-line instruction addressed to the coding agent ("Read this document fully, inventory existing instrumentation first, propose a gap list, and wait for approval before writing code").

Then — before finishing — show the builder the document and ask for feedback in one direct question: "Read it through: what's missing, what's wrong, and which threshold would you never actually act on?" Revise on their answer. The engagement isn't done until they say the document is theirs. Offer the file for download/copy so it can be uploaded to Claude Code or Cowork as-is.

## Common mistakes to catch

- The builder proposes DAU because "every SaaS tracks DAU" → return to question 4; steal metric lists, but re-derive from the value metric.
- A KPI with no action ("I just want to see it") → move to raw event layer.
- Merged churn number → split into the three types.
- Binary "completed onboarding" flag → per-step events.
- No exit-reason capture on cancellation → add the one-question capture.
- Vanity precision (five dashboards before ten users) → for tiny cohorts, note in the spec that interviews outrank charts; the qualitative layer carries more signal than percentages of n=8.
- A hand-fed tracking doc (a Notion page someone must remember to update) proposed as the KPI home → route product data to the self-writing events table plus the pushed digest; manual homes die from skipped rituals.
- Cutting a feature on low usage alone → apply the nudge-then-decide ladder first; discoverability problems look identical to bad features until you nudge.
- A support bot allowed to improvise answers about the product → bank-only answers with escalation; a confidently wrong bot about your own features is worse than no bot.
- Feedback prompts on a calendar or mid-task → behavior-triggered at completion moments only, with a cooldown; log dismissals and treat a rising dismissal rate as "asking too often."
