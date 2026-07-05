# Stakeholder Reporting

Quality data is only valuable when it reaches the people 
who can act on it, in a format they can understand, 
at a cadence that matches their decision-making cycle.

Most quality reporting does the opposite: 
it delivers all the data to everyone at the same time 
in the same format — which means practitioners get 
strategic noise and leadership gets operational detail, 
and nobody gets what they need.

This document describes how to structure quality reporting 
for different stakeholders — what to show, what to exclude, 
and how to frame it so it drives decisions rather than 
just documenting what happened.

---

## The Reporting Hierarchy

```
REPORTING LEVEL    AUDIENCE              CADENCE         FORMAT
─────────────────────────────────────────────────────────────────
Strategic          CTO, VP Eng,          Monthly /       Executive summary
                   CPO                   Quarterly       Business outcomes
                                                         Trend narrative

Tactical           Engineering           Monthly         Outcome metrics
                   Directors,                            Key risks
                   QE Director                          Decisions needed

Operational        Engineering           Weekly          Pipeline health
                   Managers,                            Team-level metrics
                   QE Leads                             Actions and blockers

Practitioner       QE Engineers,         Daily /         Pipeline results
                   Developers            Real-time       Flakiness alerts
                                                         Open defects
```

---

## Strategic Reporting — Monthly/Quarterly

**Audience:** CTO, VP Engineering, CPO, executive stakeholders  
**Goal:** Connect quality outcomes to business performance. 
Create and sustain executive support for quality investment.

**What to include:**

*3-4 headline metrics with trend*
```
▲ Defect Escape Rate: 18% → 12% (3 month trend: ↓ 6pp)
▲ Change Failure Rate: 8% → 5% (DORA elite target: <5%)
▲ Deployment Frequency: 2x/month → 1x/week
◆ Customer Defect Reports: 47 → 31 (↓ 34%)
```

*One narrative paragraph*
What changed this period, what caused the change, 
and what the direction of travel is. 
Written in business language — not "our pipeline reliability improved" 
but "our teams are releasing with more confidence, 
and the data shows fewer production incidents as a result."

*One risk or decision*
What is the most significant quality risk right now? 
Is there a decision that leadership needs to make?

**What to exclude:**
- Test pass rates
- Coverage percentages  
- Number of automated tests
- Pipeline duration details
- Individual defect lists

**Format:** One page maximum. 
If it does not fit on one page, it is not strategic reporting — 
it is operational reporting mislabelled.

---

## Tactical Reporting — Monthly

**Audience:** Engineering Directors, QE Director, 
senior engineering leadership  
**Goal:** Maintain alignment on quality direction and surface 
systemic issues that require leadership intervention.

**What to include:**

*Outcome metrics with context*

| Metric | Current | Previous | Target | Status |
|---|---|---|---|---|
| Defect escape rate | 12% | 15% | < 10% | 🟡 Improving |
| Change failure rate | 5% | 8% | < 5% | 🟢 On target |
| MTTD (median) | 4.2h | 6.1h | < 3h | 🟡 Improving |
| Unplanned work ratio | 18% | 22% | < 15% | 🟡 Improving |
| Team confidence score | 7.2/10 | 6.8/10 | > 8/10 | 🟡 Improving |

*Pipeline health summary (high level)*

```
Pipeline reliability: 94% (target: >95%)
Slow suite duration: 47 min (target: <45 min)
Active flaky tests: 8 (target: 0)
Tests currently skipped: 12 → [action: review in next sprint]
```

*QE programme highlights*
What transformation work progressed this period?
What worked, what did not?

*Key risks and blockers*
What is the most significant quality risk that 
leadership can help address?

*Coming period focus*
What are the priorities for next period?

**Format:** 2-3 pages. 
Should take 10 minutes to read and generate discussion, 
not require 30 minutes of explanation.

---

## Operational Reporting — Weekly

**Audience:** Engineering Managers, QE Leads, 
senior practitioners  
**Goal:** Maintain visibility of team-level quality health, 
surface problems early, coordinate actions.

**What to include:**

*Pipeline health by team*

| Team | Reliability | Duration | Flaky Tests | Skipped | Actions |
|---|---|---|---|---|---|
| Team A | 🟢 98% | 🟢 22min | 0 | 0 | None |
| Team B | 🔴 87% | 🟡 38min | 3 | 4 | Investigate flaky suite |
| Team C | 🟡 93% | 🟢 19min | 1 | 0 | Fix identified, in progress |

*Open quality issues by team*

| Team | Open P1 defects | Open P2 defects | Age of oldest P1 |
|---|---|---|---|
| Team A | 0 | 3 | — |
| Team B | 1 | 7 | 4 days |
| Team C | 0 | 2 | — |

*Deployments and incidents this week*

| Date | Team | Deployment | Outcome | Notes |
|---|---|---|---|---|
| Mon | Team A | v2.4.1 | ✅ Clean | |
| Wed | Team B | v1.9.3 | ⚠️ Rollback | Payment service timeout |
| Thu | Team C | v3.1.0 | ✅ Clean | |

*Actions from previous week*

| Action | Owner | Status |
|---|---|---|
| Fix flaky test in checkout suite | QE Team B | ✅ Complete |
| Review skip list | QE All | 🔄 In progress |

**Format:** One structured page, scannable. 
Sent before the weekly quality sync meeting — 
the meeting uses it as the agenda, not an explanation.

---

## Practitioner Signals — Daily/Real-time

**Audience:** QE engineers, developers  
**Goal:** Fast feedback on quality health so individuals 
can act immediately.

**What this includes:**
- Pipeline run results in CI/CD notifications (Slack, Teams)
- Flakiness alerts when a test exceeds the flakiness threshold
- New defect notifications for the team
- Synthetic monitoring alerts for production failures
- Suite duration warnings when pipelines are running slow

**Format:** Automated notifications and dashboard access — 
not a report. This information should be ambient — 
available without having to seek it out.

---

## Report Templates

See `templates/` for:
- `weekly-quality-report.md` — operational report template
- `monthly-leadership-report.md` — strategic report template

---

## The Reporting Anti-Pattern

The most common quality reporting failure is the 
"data dump" — a report that contains all the quality metrics 
because someone might want them, sent to everyone 
because the sender is not sure who needs what.

The result: nobody reads it. 
Leadership ignores it because it is too detailed. 
Practitioners ignore it because it does not tell them 
what to do. The report exists to satisfy a process, 
not to drive decisions.

**The fix:** Design reports backward from the decision. 
For each stakeholder: what decisions do they make that 
quality data should inform? 
Give them the data that informs those decisions. 
Nothing more.

---

*Back to: [Dashboard Design](../04-dashboards/dashboard-design-principles.md)*  
*Templates: [Monthly Leadership Report](../templates/monthly-leadership-report.md)*
