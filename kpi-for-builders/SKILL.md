---
name: kpi-for-builders
description: Interview a SaaS builder about their product and generate a complete KPI spec — every metric with a definition, data source, threshold, and pre-committed action — ready to hand to Claude Code (or any dev environment) for instrumentation. Use this skill whenever the user wants to define KPIs, track metrics, measure retention or churn, find drop-off or friction points, set up analytics for their app, instrument an onboarding or intake flow, prepare beta metrics, or asks anything like "what should I track," "where are users dropping off," "how do I measure if my app is working," or "help me set up analytics" — even if they never say the word "KPI."
---

# KPI Skill for SaaS Builders

Generate a KPI specification for a SaaS product by interviewing the builder first, then producing a spec document. The spec is the deliverable — it gets handed to Claude Code (or written into a Supabase/Postgres project directly) for implementation.

## Core rules

Apply these throughout. They are the philosophy of the skill, not formalities:

1. **Interview before generating.** Every builder's product creates value differently. Never produce a generic SaaS metric list. Ask the questions below, in order, and derive every KPI from the answers.
2. **No vanity metrics.** Every KPI in the spec must carry a threshold and a pre-committed action. If the builder cannot say what they would *do* when the number crosses a line, the metric doesn't go in the headline spec — it goes in the raw event layer or gets cut. Reject metrics that would only be stared at.
3. **Instrument everything, headline few.** Log raw events cheaply and comprehensively (logins, feature clicks, session start/end, every step of every flow) because data not captured can never be collected retroactively. But keep the headline KPI list short — a handful of numbers with thresholds and actions. The failure mode is not tracking too much; it is staring at too much, or steering by the wrong default.
4. **Per-step, never pass/fail.** Any multi-step flow (intake, profile setup, signup wizard, payment flow, connect-your-accounts) gets an event logged per step, so the spec can show *where* people drop, not just *that* they dropped. "68% completed" tells you something is wrong. "Q3→Q4 lost 17%" tells you what to fix.
5. **Derive engagement cadence from the value metric, not from DAU by default.** A product used per-event (per booked call, per invoice, per campaign) can have healthy retention at low daily logins. Setting a DAU threshold on such a product triggers "rescue" outreach to happy customers. Ask how often a healthy user *should* engage, given what the product does, and set cadence metrics accordingly.
6. **Scope guard.** This skill defines and specifies KPIs. It does not build dashboards. If the user asks for the dashboard, produce the spec first and note that the spec is the input to that build.

## The interview

Ask these in order. Ask one cluster at a time — do not dump all questions at once. Pull answers from context where the conversation already contains them, and confirm rather than re-ask.

**1. Value metric.** "What single event best measures the value your product delivers? Not logins — the thing that, when it happens, your customer got what they pay for." (Examples: prep brief delivered, invoice sent, video published, report generated.) Everything else in the spec hangs off this answer.

**2. Activation and time-to-value.** "What is the aha moment — the first time a new user experiences that value? How fast should signup → first value be, ideally?" Define the activation event precisely (it is usually 'first occurrence of the value metric') and set time-to-first-value as a first-class KPI.

**3. Multi-step flows.** "List every flow between signup and value where the user has to invest effort: profile setup, intake questions, connecting accounts, configuration, payment. For each, how many steps?" Every flow named here gets per-step instrumentation in the spec.

**4. Engagement cadence.** "How often should a *healthy, happy* user engage — daily, weekly, per-event? What does 'per-event' mean for your product?" Use the answer to choose the stickiness metric (DAU/WAU only if the product is genuinely daily-use; otherwise weekly actives or usage-per-triggering-event).

**5. Churn mechanics.** "How do users pay (subscription? usage?), and how do they leave — can they cancel in-app? Do you have failed-payment handling?" Needed to specify all three churn types below.

**6. Thresholds and pre-committed targets.** For each candidate KPI: "What number would make you act, and what exactly would you do?" Also ask for end-of-period targets up front (e.g., day-60 beta targets) — pre-committing targets before seeing data is what makes the numbers honest.

## Frameworks to apply (name them in the spec)

These come from Wes Bush's *Product-Led Growth* and give builders shared vocabulary:

- **Value metric** — the unit of value exchange; the anchor for pricing, activation, and engagement metrics alike.
- **Time-to-value (TTV)** — "value achieved" is a stronger signal than signups; the master KPI for onboarding.
- **Bowling Alley Framework** — map the straight-line path of mission-critical steps to the aha moment, then attach **product bumpers** (in-app guides, checklists, tooltips) and **conversational bumpers** (triggered emails, nudges, personal outreach) at each drop-off point. In this spec, the *action* attached to a funnel KPI is always a bumper of one of these two types.
- **Value gap** — the distance between promised value (marketing copy) and experienced value (measured reality). If the product promises "5-minute setup," measure actual median setup time; the gap is itself a KPI.

## Output: the KPI spec

ALWAYS produce the spec as a markdown document using this exact structure. Every headline KPI uses the five-field entry format.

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
4. **Engagement** — the cadence-appropriate stickiness metric from question 4; session depth; feature adoption (which shipped features get touched — pairs with thumbs up/down or rating data if present); support/chatbot volume as a confusion signal (high question volume on a flow often means the flow, not the users, is the problem).
5. **Retention & churn** — three distinct metrics, never merged:
   - *Voluntary churn* — active cancellations, paired with a mandatory one-question exit capture ("what's the main reason?"). Count without cause cannot drive action.
   - *Involuntary churn* — failed payments / expired cards. The fix is dunning emails and card-update nudges, not product changes; merging this with voluntary churn makes builders fix the wrong thing.
   - *Silent churn (leading indicator)* — paying but not using: "no value-metric event in N days" or "active last week, not this week." Threshold action is personal outreach *before* cancellation ("I noticed you've only logged in twice — I'd love to understand your needs").
6. **Technical friction** — generation/processing failure rate, API errors, transcription/upload failures, email bounces. Drop-off that looks behavioral is often a silent error; specify error events so behavioral and technical friction can be told apart.
7. **Value gap** — promised claim vs. measured median (state both).
8. **Unit economics** — cost per active user, actual vs. projected.
9. **Qualitative layer** — pulse questions on a schedule (e.g., ~6 one-tap questions spread over a 60-day beta, with an optional free-text box); power-user and low-user strata flagged automatically for founder interviews (interview across the full spectrum, not just fans).
10. **Growth loop** (when applicable) — referral rate once a sharing incentive exists.

## Handing off to implementation

End the spec with a short "Implementation notes" section: recommend a single append-only events table (event name, user id, timestamp, JSON properties) with KPIs computed as queries/views on top — this is the cheapest schema that satisfies "instrument everything" and works in Supabase/Postgres out of the box. Note which KPIs need a scheduled job (silent-churn flags, day-30 underutilization checks) versus a query. The spec plus these notes is what gets pasted into Claude Code.

## Common mistakes to catch

- The builder proposes DAU because "every SaaS tracks DAU" → return to question 4; steal metric lists, but re-derive from the value metric.
- A KPI with no action ("I just want to see it") → move to raw event layer.
- Merged churn number → split into the three types.
- Binary "completed onboarding" flag → per-step events.
- No exit-reason capture on cancellation → add the one-question capture.
- Vanity precision (five dashboards before ten users) → for tiny cohorts, note in the spec that interviews outrank charts; the qualitative layer carries more signal than percentages of n=8.
