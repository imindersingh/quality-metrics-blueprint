# Production Quality Signals

Quality does not end at deployment. For most systems, 
production is the only environment that accurately represents 
real usage — real traffic patterns, real data, real user behaviour. 
The quality signals available in production are correspondingly 
more honest than anything available pre-deployment.

This document covers the production quality signals that matter, 
how to instrument for them, and how to connect them to 
the broader quality metrics framework.

---

## The Observability Foundation

Meaningful production quality signals require observability infrastructure. 
Without it, production quality is a black box — 
you find out something went wrong when a customer tells you.

**The three pillars of observability:**

**Logs:** Structured records of what happened — 
errors, key business events, system state changes. 
Structured logs (JSON, key-value) are searchable and aggregatable. 
Unstructured logs are noise at scale.

**Metrics:** Numerical measurements over time — 
error rates, response times, throughput, resource utilisation. 
The basis for dashboards, alerting, and trend analysis.

**Traces:** End-to-end records of how a request travelled 
through the system — which services were called, 
how long each took, where errors occurred. 
Essential for debugging distributed systems.

For quality engineering purposes, the most important 
is the connection between these signals and 
business-meaningful quality outcomes — 
not just that a service threw a 500, 
but that it threw a 500 while processing 
a payment for a specific customer segment.

---

## Key Production Quality Signals

### Error Rate

**What it is:**  
The proportion of requests that result in errors — 
typically 4xx client errors and 5xx server errors.

**Why it matters:**  
Error rate is the most direct production quality signal available. 
A rising error rate means something is wrong. 
The question is whether it is rising gradually (degradation) 
or suddenly (incident).

**Measurement:**
```
Error Rate = Error responses / Total requests × 100

Breakdown by:
- Error type (4xx client vs 5xx server)
- Service or endpoint
- User segment or customer type
- Deployment version
```

**Alerting:**  
Set error rate baselines per service. Alert when:
- Error rate exceeds baseline by more than X%
- Error rate is above Y% for more than Z minutes

**Connection to quality metrics:**  
Sudden error rate increases after a deployment → 
contribute to change failure rate. 
Sustained elevated error rates → 
contribute to customer defect rate and 
unplanned work when they require engineering response.

---

### Response Time / Latency

**What it is:**  
The time taken to respond to requests, 
measured at multiple percentiles.

**Why percentiles matter over averages:**  
An average response time of 200ms is meaningless if 
1% of users are experiencing 10 second response times. 
Report P50, P90, P95, and P99.

**Measurement:**
```
P50 (median): 50% of requests are faster than this
P90: 90% of requests are faster than this
P95: 95% of requests are faster than this  
P99: 99% of requests are faster than this
```

**Alerting:**  
Set latency SLOs (Service Level Objectives) per service. 
Common structure:
```
SLO: 99% of requests respond within 500ms over any 30-day window
Error budget: 1% of requests × 30 days × 24h × 60min = 432 minutes
Alert when error budget is burning faster than expected
```

---

### Availability

**What it is:**  
The proportion of time the service is available and responding 
to requests within acceptable parameters.

**Formula:**
```
Availability = (Total time - Downtime) / Total time × 100

"Downtime" definition must be precise:
- Service returning 5xx? 
- Service responding above latency SLO?
- Service unavailable entirely?
Define this before measuring it.
```

**Industry availability targets:**

| Availability | Annual downtime | Typical context |
|---|---|---|
| 99% | ~87.6 hours | Basic internal tools |
| 99.9% | ~8.7 hours | Standard SaaS |
| 99.95% | ~4.4 hours | Business-critical SaaS |
| 99.99% | ~52 minutes | High-availability systems |
| 99.999% | ~5 minutes | Mission-critical systems |

**Connection to QE:**  
Availability directly reflects the effectiveness of 
release validation and change management practices. 
Availability SLO breaches following deployments → 
change failure rate metric. 
Availability SLO tracking → 
headline quality metric for business stakeholders.

---

### Business Transaction Success Rate

**What it is:**  
The proportion of key business transactions that complete successfully — 
not just that the API returned 200, but that the business 
operation succeeded.

**Why technical metrics alone are insufficient:**  
A payment API can return 200 OK while silently failing to 
process the payment. An order creation API can return 201 Created 
while creating a malformed order that fails downstream. 
Technical error rates do not capture these silent failures.

**Examples:**
```
Payment processing success rate:
  Payments successfully processed / Payments attempted × 100

User registration completion rate:
  Users who complete registration / Users who begin registration × 100

Document processing success rate (AI systems):
  Documents successfully extracted / Documents submitted × 100
```

**Why this matters for quality:**  
Business transaction success rates are the quality signal 
that matters most to the business. 
They are also the hardest to instrument because they require 
understanding what "success" means for each business operation — 
not just what the API returned.

This is a QE contribution to observability design — 
advocating for business-meaningful quality signals, 
not just technical health metrics.

---

### Deployment Quality Signals

**What they are:**  
Quality signals measured immediately after deployment 
to validate release quality before full traffic rollout.

**Key deployment quality signals:**

*Error rate delta:*
```
Error Rate (post-deploy) - Error Rate (pre-deploy) = Deployment Error Delta

If delta > threshold → flag for investigation before full rollout
```

*Performance regression:*
```
P95 latency (post-deploy) vs P95 latency (pre-deploy)

If regression > X% → flag for investigation
```

*Business metric anomaly:*
```
Conversion rate, transaction volume, or other business metrics 
compared to equivalent period pre-deploy.

Significant drop → deployment may have introduced a quality regression
```

**Integration with deployment pipeline:**  
These signals should be evaluated automatically after each deployment — 
ideally as part of a canary or progressive rollout strategy. 
The deployment system reads these signals and either 
continues the rollout (signals healthy) or 
triggers rollback (signals degraded).

---

## Synthetic Monitoring

Synthetic monitoring runs scripted checks against production 
on a scheduled basis — validating that critical paths are 
working before real users encounter failures.

**What it covers:**  
Critical user journeys that must be working at all times. 
Not comprehensive test coverage — a focused subset of 
the most business-critical paths.

**Example synthetic checks:**
- Can a user log in?
- Can a user complete the primary purchase journey?
- Does the most critical API endpoint respond within SLA?
- Is the most important data retrieval path returning correct results?

**Cadence:**  
Every 5-15 minutes for critical paths.

**Alerting:**  
Immediate on failure — synthetic monitoring failures 
represent real customer impact or impending impact.

**Implementation:**  
Purpose-built synthetic monitoring tools (Datadog Synthetics, 
Checkly, New Relic Synthetics) or lightweight custom scripts 
in CI/CD infrastructure. 
The implementation matters less than the discipline of 
running it consistently and acting on failures.

---

## Connecting Production Signals to Quality Metrics

```
PRODUCTION SIGNAL          →  QUALITY METRIC

Error rate spike after deploy  →  Change failure rate (numerator)
Availability SLO breach        →  Change failure rate / MTTR
Error rate sustained high      →  Defect escape rate (production defect)
Synthetic monitor failure      →  Production defect / MTTD
Business transaction drop      →  Customer-reported defect / Cost of quality
```

This connection is what makes production observability 
a quality engineering concern — not just an operations concern. 
The production signals feed the quality metrics. 
The quality metrics inform the quality strategy. 
The quality strategy shapes the testing approach. 
The testing approach determines what reaches production.

---

*Next: [Dashboard Design](../04-dashboards/dashboard-design-principles.md)*  
*Templates: [Weekly Quality Report](../templates/weekly-quality-report.md)*
