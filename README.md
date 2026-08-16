# KPI Skill for SaaS Builders

A Claude skill that interviews you about your product and generates a complete KPI spec — every metric with a definition, data source, threshold, and pre-committed action — ready to hand to Claude Code for instrumentation.

Built by [Kalilah Hudson](https://khudco.com), KHUD Branding Studio, for the Women Build AI GTM Accountability Group.

## What it does

Instead of handing you a generic SaaS metrics list, the skill asks six questions in order:

1. **Value metric** — the single event that measures the value your product delivers
2. **Activation & time-to-value** — the aha moment, and how fast signup → first value should be
3. **Multi-step flows** — every effort-requiring flow between signup and value (intake, profile setup, wizards)
4. **Engagement cadence** — how often a *healthy* user should engage (not DAU by default)
5. **Churn mechanics** — how users pay and how they leave
6. **Thresholds & targets** — the number that makes you act, and what exactly you'll do

Then it outputs a KPI spec: a raw event layer (log everything) plus a short headline KPI list (steer by few), covering activation, per-step funnel drop-off, engagement, three types of churn (voluntary, involuntary, silent), technical friction, value gap, unit economics, and a qualitative layer.

## Core principles

- **No vanity metrics** — a KPI without a threshold and a pre-committed action gets rejected
- **Per-step, never pass/fail** — funnels show *where* people drop, not just that they dropped
- **Instrument everything, headline few** — log raw events cheaply; watch a handful of numbers
- **Derive cadence from your value metric** — a per-event product can be healthy at low daily logins

Frameworks drawn from Wes Bush's *Product-Led Growth* (value metric, time-to-value, Bowling Alley bumpers, value gap).

## Install

**Claude.ai:** download `kpi-for-builders.skill` and upload it in a chat, or add via Settings → Skills.

**Claude Code:** copy the `kpi-for-builders/` folder into your skills directory (e.g. `~/.claude/skills/`).

Then say something like: *"Help me define KPIs for my app"* — the interview starts from there.

**Visual guide:** [kpi-stages-for-builders.html](kpi-stages-for-builders.html) — a stage-by-stage walkthrough of which KPIs to watch as your SaaS grows.

## License

MIT — use it, adapt it, teach it.
