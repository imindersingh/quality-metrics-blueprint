# Business Quality Metrics

The metrics in this document are the ones that connect quality 
engineering to business outcomes. They are the metrics that belong 
in leadership conversations, in OKRs at the engineering director level, 
and in the business case for quality investment.

They require more effort to collect than test suite metrics. 
They are also the only metrics that will sustain long-term 
stakeholder support for quality investment.

---

## Metric 1: Defect Escape Rate

**The most important quality metric.**

**Definition:**  
The proportion of defects that reach production compared to 
all defects found across all environments.

**Formula:**
```
Defect Escape Rate = 
  Production Defects 
  ─────────────────────────────────────────────────────── × 100
  Production Defects + Pre-Production Defects Found

Example:
  Month: 8 production defects, 47 pre-production defects
  Escape Rate = 8 / (8 + 47) × 100 = 14.5%
```

**What it tells you:**  
How effective your pre-production quality practices are at 
preventing defects from reaching customers. 
A declining escape rate means your practices are improving. 
A stable or increasing escape rate means something is wrong, 
regardless of what your test coverage says.

**Classification requirements:**  
For this metric to work, defects must be consistently classified 
as production or pre-production. Define this clearly:
- Production: raised by a customer, caught by monitoring, 
  or found in a live environment after release
- Pre-production: everything caught before production deployment

**Targets by maturity:**

| Maturity Level | Typical Range | Direction |
|---|---|---|
| Early (minimal automation) | 30-50% | Reduce |
| Developing | 15-30% | Reduce |
| Mature | 5-15% | Maintain/reduce |
| Advanced | < 5% | Maintain |

**Reporting cadence:** Monthly  
**Audience:** Engineering leadership, QE leadership

---

## Metric 2: Customer-Reported Defect Rate

**Definition:**  
Number of defects reported by customers per period, 
or as a proportion of active users / transactions.

**Why it's different from defect escape rate:**  
Defect escape rate counts all production defects, 
including those caught by internal monitoring or synthetic tests. 
Customer-reported defect rate measures what actually reached 
and impacted customers — the highest-cost failure mode.

**Formula (count-based):**
```
Customer Defect Rate = Customer-reported defects per [month / quarter]
```

**Formula (rate-based, better for growing products):**
```
Customer Defect Rate = 
  Customer-reported defects 
  ────────────────────────── per 10,000 user sessions (or transactions)
  [Period user sessions]
```

**Targets:** Set based on your baseline. 
Direction is always: reduce. 
Trend over time matters more than absolute number.

**Reporting cadence:** Monthly  
**Audience:** Product leadership, engineering leadership, executive team

---

## Metric 3: Cost of Quality

**Definition:**  
The total cost incurred due to quality failures — 
both the cost of prevention and the cost of failure.

**Why it matters:**  
Quality investment is difficult to justify in abstract. 
When quality failures have a quantified cost, 
the ROI of quality investment becomes concrete.

**Components:**

*Cost of failures (external):*
- Customer support tickets related to defects × average handling cost
- SLA penalties and refunds
- Customer churn attributable to quality issues × LTV impact
- Regulatory fines (where applicable)
- Reputational impact (harder to quantify)

*Cost of failures (internal):*
- Engineering time spent on unplanned defect fixes
- Incident management time
- Rollback and re-deployment costs
- Rework from late-cycle defect discovery

*Cost of prevention:*
- QE team salaries and tooling
- Time developers spend writing tests
- Pipeline infrastructure

**How to use it:**  
The goal is not to minimise prevention costs — 
that reduces quality. The goal is to show that prevention costs 
are lower than failure costs, making the case for investment. 
When the cost of a single major incident exceeds the annual 
cost of the quality practices that would have prevented it, 
the business case is obvious.

**Reporting cadence:** Quarterly  
**Audience:** Executive team, finance leadership

---

## Metric 4: Mean Time to Detect (MTTD)

**Definition:**  
The average time between when a defect is introduced 
and when it is detected.

**Why it matters:**  
Earlier detection means lower fix cost, lower customer impact, 
and better engineering confidence. 
MTTD measures how far left your actual detection is — 
not your stated shift-left ambition.

**Measurement approach:**  
Track where defects are detected:

| Detection Point | Score | Description |
|---|---|---|
| Developer (pre-commit) | 5 | Caught before it leaves the developer's environment |
| CI pipeline | 4 | Caught by automated tests in the pipeline |
| QA environment | 3 | Caught in a dedicated test environment |
| Staging | 2 | Caught in pre-production |
| Production | 1 | Reached live environment |

Report as distribution across these points, 
and track the distribution shift over time.

**Target direction:** Shift distribution toward higher scores — 
more defects detected earlier.

**Reporting cadence:** Monthly  
**Audience:** Engineering managers, QE leadership

---

## Metric 5: Unplanned Work Ratio

**Definition:**  
The proportion of engineering team capacity consumed 
by unplanned quality-related work — 
emergency fixes, production incidents, defect rework — 
vs planned feature and improvement work.

**Why it matters:**  
High unplanned work is the visible consequence of 
poor quality practice. Teams with low unplanned work 
ratios can sustain higher delivery velocity because 
they are not constantly firefighting.

**Formula:**
```
Unplanned Work Ratio = 
  Hours on unplanned quality work 
  ──────────────────────────────── × 100
  Total engineering hours

Unplanned quality work includes:
- Production incident response
- Emergency hotfixes
- Defect rework from late-cycle discovery
- Rollback and re-deployment
```

**Targets:**

| Level | Ratio | Description |
|---|---|---|
| Struggling | > 25% | More than 1 day per week per engineer on fire-fighting |
| Developing | 15-25% | Significant but manageable |
| Healthy | 5-15% | Some unplanned work, mostly managed |
| Advanced | < 5% | Rare exceptions |

**Reporting cadence:** Monthly  
**Audience:** Engineering managers, engineering leadership

---

## Metric 6: Release Confidence Score

**Definition:**  
A qualitative measure of how confident engineering teams 
feel in the quality of what they are releasing.

**Why it matters:**  
Quantitative metrics tell you what happened. 
This metric tells you what the people doing the work feel — 
which often predicts problems before they show up in the data.

**Measurement:**  
Simple survey, per sprint or per release:  
*"On a scale of 1-10, how confident are you in the quality 
of what the team shipped this sprint?"*

Optionally: *"What is the biggest quality concern you have 
about what was shipped?"* (open text)

**How to use it:**  
Track trend over time. Investigate low scores immediately — 
the open text responses often surface issues 
that no other metric was capturing. 
Celebrate high and improving scores with the team.

**Reporting cadence:** Per sprint or monthly  
**Audience:** Engineering managers, QE leads

---

## Connecting Metrics to Business Language

When presenting quality metrics to leadership, 
translate from engineering metrics to business outcomes:

| Engineering metric | Business framing |
|---|---|
| Defect escape rate improving | "Fewer production issues reaching our customers" |
| MTTD reducing | "We are catching problems earlier, when they are cheaper to fix" |
| Change failure rate | "X% of our releases require emergency response — we are targeting Y%" |
| Unplanned work ratio | "Our engineers are spending X hours per week on fire-fighting instead of building" |
| Customer defect rate | "Customers are experiencing fewer quality issues — down X% this quarter" |

The numbers are the same. The framing connects to what leadership cares about.

---

*Back to: [DORA Metrics](./dora-metrics.md)*  
*Next: [Production Quality Signals](../03-observability/production-quality-signals.md)*
