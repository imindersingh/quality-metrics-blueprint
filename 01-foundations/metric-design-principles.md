# Metric Design Principles

A metric that is not acted on is decoration. 
A metric that drives the wrong behaviour is dangerous. 
Most quality metric frameworks contain both.

These principles are the foundation for designing metrics 
that produce genuine insight and drive the right behaviour.

---

## Principle 1: Measure Outcomes, Not Outputs

**Outputs** are what QE does: tests written, tests run, coverage percentage.  
**Outcomes** are what changes as a result: fewer defects reaching production, 
faster detection of problems, higher engineering confidence.

The conflation of outputs with outcomes is the root cause 
of most broken quality metric frameworks. 
When you measure outputs, you get more outputs. 
When you measure outcomes, you get improvement.

| Output metric | What it drives | Outcome metric | What it drives |
|---|---|---|---|
| Number of test cases | Writing more tests | Defect escape rate | Preventing defects reaching production |
| Automation coverage % | Automating easy things | Mean time to detect | Catching problems faster |
| Tests run per sprint | Activity volume | Change failure rate | More confident releases |
| Defects found by QE | Finding bugs late | Customer-reported defects | Reducing customer impact |

**The practical test:** 
If a metric could be improved without actually improving quality, 
it is an output metric.

---

## Principle 2: Define Before You Measure

Metrics that are defined after data is collected will be 
defined to make things look good. This is human nature, 
not bad faith — but it produces metrics that confirm 
the organisation is doing well rather than metrics 
that reveal whether it actually is.

For every metric:
1. Define what it measures, precisely
2. Define how it is calculated, including what counts and what does not
3. Define the threshold — what is good, what is concerning, what is failing
4. Define the action — what happens when the threshold is breached?

Do this before collecting data. If the threshold is set after 
seeing the data, it will be set at whatever the data shows.

---

## Principle 3: Every Metric Has a Dark Side

Every metric creates an incentive to optimise for the metric — 
which is not always the same as optimising for the outcome.

Before adopting a metric, ask: *how could this metric be improved 
without actually improving quality?*

| Metric | Gaming risk |
|---|---|
| Defect escape rate | Don't raise defects pre-production — let them escape |
| Test pass rate | Disable or skip failing tests |
| Coverage % | Write tests that hit lines without asserting anything meaningful |
| Pipeline duration | Remove slow tests rather than making them faster |
| Defects found in QA | Find lots of low-severity defects; miss high-severity ones |

The response to dark side risk is not to avoid the metric — 
it is to pair it with a complementary metric that makes gaming visible. 
Defect escape rate + defects found in QA together make the gaming obvious. 
Pass rate + flakiness rate together distinguish genuine passes from managed failures.

---

## Principle 4: Metrics Must Reach Decision Makers

A quality metric that only QE sees is a QE metric. 
It may be useful internally. It will not drive organisational change.

Metrics that change how engineering managers, product leaders, 
and executive sponsors make decisions are the ones that matter 
for transformation. This requires:

- Right metric for the right audience 
  (not dumping all QE metrics into one dashboard)
- Right framing — business impact language, not QE jargon
- Right cadence — engineering managers need weekly signals, 
  leadership needs monthly trends
- Right action — every metric presented to a decision maker 
  should be accompanied by what it means and what response is expected

---

## Principle 5: Trend Over Snapshot

A single metric reading tells you where you are. 
A trend tells you whether you are improving, stable, or degrading — 
and at what rate.

Organisations that only look at snapshot metrics cannot distinguish 
between stable performance and slow decline. 
Trends are the early warning system.

**Practical implication:**  
Every metric should have a minimum of three periods of history 
before it is used for decisions. New metrics need time to establish 
a baseline before thresholds and trends can be meaningfully read.

---

## Principle 6: Fewer, Better

A quality dashboard with 40 metrics produces analysis paralysis 
and metric fatigue. Nobody knows which numbers matter. 
The most important signals get lost in the noise.

For most organisations, 6-8 carefully chosen metrics at each level 
of the hierarchy provide more actionable insight than 
30 metrics tracked without prioritisation.

**Metric audit question:**  
If this metric improved by 20%, would it change a decision? 
If not, remove it.

---

## Principle 7: Qualitative Complements Quantitative

Numbers tell you what is happening. 
People tell you why.

The most complete quality measurement programmes include 
qualitative signals alongside quantitative ones:

- Engineering team quality confidence surveys 
  (what do the people doing the work think?)
- Regular retrospective themes 
  (what friction are teams experiencing repeatedly?)
- Production incident learnings 
  (what systemic issues are incidents revealing?)

Qualitative signals often surface the cause of 
quantitative metric changes before the metrics themselves 
reveal the problem.

---

## The Metric Design Canvas

For each metric you are considering, complete this canvas:

```
METRIC NAME:

What it measures:
[Precise definition — what counts as an instance of this metric]

How it is calculated:
[Formula or calculation method]

Data source:
[Where does this data come from?]

Audience:
[Who sees this metric and acts on it?]

Cadence:
[How often is it measured and reported?]

Baseline:
[What is the current value? When was it established?]

Target:
[What should this metric be? By when?]

Threshold:
[At what value does this trigger concern? Action?]

Action on threshold breach:
[What happens when the threshold is breached?]

Dark side risk:
[How could this metric be gamed without improving quality?]

Complementary metric:
[What other metric makes gaming of this one visible?]

Retire when:
[Under what conditions does this metric stop being useful?]
```

---

*Next: [The Metric Framework](../02-metric-framework/dora-metrics.md)*
