# Quality Metrics Anti-Patterns

The metrics that make quality look good while 
quality deteriorates. These appear in most quality 
dashboards. They are not harmless.

---

## Anti-Pattern 1: Coverage Theatre

**What it looks like:**  
The primary quality metric is code coverage percentage. 
The target is 80% (or 70%, or whatever the number is). 
Tests are written to hit lines rather than to verify behaviour. 
The coverage number goes up. Defect escape rate does not change.

**Why it happens:**  
Coverage is measurable, automatable, and produces a satisfying number. 
It looks like progress.

**Why it fails:**  
A test that calls a function but asserts nothing meaningful 
increments coverage without providing any protection. 
Organisations have 80% coverage and significant defect escape rates 
simultaneously — all the time.

**The tell:** Ask "what does our coverage metric actually cover?" 
If the answer is "lines of code," ask "what percentage of our 
critical business scenarios are covered?" 
These are usually different numbers.

**The fix:**  
Replace coverage percentage with defect escape rate as the 
primary quality metric. Keep coverage as a floor metric 
(minimum acceptable standard) rather than a target. 
Supplement with scenario coverage — what proportion of 
defined business scenarios have automated coverage?

---

## Anti-Pattern 2: Pass Rate Optimism

**What it looks like:**  
The CI pipeline has a 98% pass rate. 
The 2% failure rate is attributed to "known flaky tests." 
The flaky tests are listed. None of them are fixed. 
The 98% pass rate continues to be reported as healthy.

**Why it happens:**  
Fixing flaky tests is effort that competes with feature delivery. 
Reporting the failure rate without noting that flakiness 
is unaddressed is a natural human tendency.

**Why it fails:**  
A pipeline with 2% random failures cannot be trusted. 
Engineers develop alert fatigue. Real failures get attributed 
to flakiness. Genuine quality signals are lost in the noise.

**The tell:** What proportion of pipeline failures are 
investigated and found to be genuine defects? 
If the answer is close to zero, the failure rate is 
not measuring quality — it is measuring infrastructure noise.

**The fix:**  
Flakiness rate as a separate, tracked metric with a zero-tolerance policy. 
Quarantine flaky tests with an active fix process. 
Pass rate is only meaningful on a reliable test suite.

---

## Anti-Pattern 3: Defect Volume as Quality Signal

**What it looks like:**  
QE reports the number of defects found per sprint as 
a measure of quality activity. 
High defect counts are interpreted as thorough testing. 
Low defect counts create anxiety that testing is being missed.

**Why it happens:**  
Defect counts are easy to measure and feel like evidence 
of QE value. In gatekeeper QE models, defect counts 
are explicitly how QE justifies its existence.

**Why it fails:**  
This metric incentivises finding bugs late — 
in QA rather than in development — 
and discourages practices that prevent bugs from being 
created in the first place. 
A mature quality practice should find fewer bugs in QA 
because more are being prevented upstream. 
A metric that treats this improvement as a failure 
is pointing in the wrong direction.

**The tell:** If defect counts going down creates concern 
rather than satisfaction, you have this anti-pattern.

**The fix:**  
Replace defect volume with defect escape rate and MTTD. 
Celebrate preventing defects, not finding them late.

---

## Anti-Pattern 4: The Vanity Dashboard

**What it looks like:**  
A quality dashboard with 30+ metrics, 
all trending in the right direction, 
prominently displayed in the engineering area. 
Leadership references it as evidence of quality improvement. 
Nobody can articulate which 3 metrics most indicate 
whether quality is genuinely improving.

**Why it happens:**  
Dashboards are easy to build. 
More metrics feel more rigorous. 
A green dashboard generates positive feedback.

**Why it fails:**  
When everything is a metric, nothing is a metric. 
The most important signals are buried. 
Leadership is presented with a picture of health 
rather than an honest view of quality.

**The tell:** Ask anyone who presents the dashboard: 
"which three metrics would concern you most if they degraded?" 
If they cannot answer immediately and consistently, 
the dashboard is decoration.

**The fix:**  
Identify 4-6 outcome metrics that genuinely indicate 
quality health. Make those the headline. 
Everything else is available but not emphasised.

---

## Anti-Pattern 5: The Lagging Indicator Trap

**What it looks like:**  
Quality reporting focuses almost entirely on 
post-release metrics — production incidents, 
customer defects, change failure rate. 
These metrics look good until they suddenly look bad, 
at which point the damage is already done.

**Why it happens:**  
Production metrics are the most "real" — 
they reflect what actually happened to customers. 
They are also the most visible to leadership.

**Why it fails:**  
Lagging indicators tell you about the past. 
By the time customer defect rate is increasing, 
the practices that caused it have already been 
running for weeks or months. 
You are measuring the consequences of decisions 
you could have changed much earlier.

**The fix:**  
Balance lagging indicators (production metrics) 
with leading indicators (pipeline health, 
team confidence, MTTD, shift-left adoption). 
Leading indicators tell you where you are heading 
before you arrive there.

---

## Anti-Pattern 6: Reporting to QE, Not to Engineering

**What it looks like:**  
Quality metrics are owned by QE, reported by QE, 
and primarily seen by QE. 
Engineering managers see a summary occasionally. 
Leadership sees it in QE updates.

**Why it happens:**  
QE built the measurement infrastructure. 
Quality metrics feel like a QE responsibility.

**Why it fails:**  
When engineering managers do not own quality metrics — 
when defect escape rate, change failure rate, and unplanned 
work ratio are QE numbers rather than engineering numbers — 
there is no structural accountability for improving them. 
QE can report. Nobody outside QE changes their behaviour 
based on what QE reports.

**The fix:**  
Quality outcome metrics are engineering metrics. 
They appear in engineering leadership dashboards, 
in engineering manager OKRs, and in 
engineering all-hands alongside delivery velocity. 
QE produces the data. Engineering owns the outcomes.

---

*Back to: [Metric Design Principles](../01-foundations/metric-design-principles.md)*
