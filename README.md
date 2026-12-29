# AI Credit Risk Early Warning System: Project Plan for RBC

A complete project management plan for a 12-month, **CAD $2M** project that adds a machine-learning early-warning layer to a bank's small-business credit-risk process, so analysts can spot high-risk accounts before payments are missed.

**Methods:** project charter, SMART objectives, Balanced Scorecard, stakeholder analysis, WBS, critical path (two-pass method), RACI, resource histogram, time-phased budget and S-curve, Gantt chart, earned value analysis, quality metrics, risk register (EMV)
**Tools:** PowerPoint, Excel
**Context:** Group project (Group 5), MGMT 51463 Project and Performance Management, Sheridan College (Fall 2026). A student proposal, not affiliated with or endorsed by RBC.

📄 [View the full plan (PDF, 37 slides)](presentation/RBC-AI-Credit-Risk-Project-Plan.pdf)

## My role

I owned the **Balanced Scorecard and KPIs, stakeholder analysis, budget S-curve, milestones and risk register**, and worked with the team on the rest of the plan.

---

## The project at a glance

| | |
|---|---|
| **Budget** | CAD $2,000,000 (base cost $1,740,990 + $104,000 contingency reserve + $155,010 management reserve) |
| **Duration** | 52 weeks: 29 activities, 20 on the critical path, 10 milestones |
| **Resources** | 8,071 hours across 10 roles and 17 people, peaking at 1,086 hours in month 6 |
| **Status at week 13** | Amber: CPI 0.95, SPI 0.90 (hypothetical data), forecast still within $2M |

**Objectives (SMART):** 20 to 30% faster risk identification, 15 to 20% fewer unnecessary alerts, at least 85% model accuracy, 100% of analysts trained before the pilot, and CPI and SPI of at least 0.95 at every phase review.

**Key constraint:** the system only supports decisions. A human analyst reviews every high-risk alert before any action is taken.

---

## Balanced Scorecard and KPIs

12 KPIs across four perspectives, each tied to RBC's vision of growing AI-driven small-business credit decisions from 45% to 90% by 2027.

| Perspective | Example KPI | Target |
|---|---|---|
| Financial | Credit losses on monitored accounts | 10% lower within 12 months |
| Customer | Flagged clients contacted within 5 business days | At least 85% |
| Internal process | Accuracy in flagging high-risk accounts | 85% or higher |
| Learning and growth | Post-training test score | At least 80% |

![Balanced Scorecard](images/01-balanced-scorecard.png)

## Stakeholder analysis

17 stakeholders, 12 with high influence. The credit-risk analysts matter most: they review every alert but start out resistant, so the plan brings them into the pilot and trains all of them first.

![Stakeholder matrix](images/02-stakeholder-matrix.png)

## Scope and schedule

**Work Breakdown Structure:** 6 major deliverables broken down to level 5.

![Work Breakdown Structure](images/03-work-breakdown-structure.png)

**Network diagram and critical path:** forward and backward pass across 29 activities. 20 activities have zero slack, so any delay to them moves the end date.

![Network diagram](images/04-network-diagram-critical-path.png)

**Gantt chart and milestones:** 10 milestones, from project kick-off (week 0) to system deployed and handed over (week 52).

![Gantt chart](images/07-gantt-chart.png)

## Budget and S-curve

Labour is about half of the base cost. Spending rises fastest in months 5 and 6, when the AI platform licence, model training and testing overlap.

| Budget breakdown | S-curve |
|---|---|
| ![Budget breakdown](images/05-budget-breakdown.png) | ![S-curve](images/06-s-curve.png) |

## Earned value analysis (week 13, hypothetical data)

A data-quality risk occurred during data cleaning and put the project one week behind.

| CV | SV | CPI | SPI | EAC range |
|---|---|---|---|---|
| −$16,985 | −$35,078 | 0.95 | 0.90 | $1,861,975 to $1,941,491 |

**Recovery plan:** add a data engineer for 2 weeks (about $8,600), overlap the next critical activity, and review CPI and SPI weekly until both reach 0.95.

![Earned value analysis](images/08-earned-value-analysis.png)

## Risk register

5 threats and 5 opportunities, each rated by probability and impact, with an expected monetary value (EMV) and a response strategy. The contingency reserve comes straight from the EMVs: **$161,000 threats − $57,000 opportunities = $104,000.**

| Top threat | EMV | Response |
|---|---|---|
| Old credit data has gaps or mistakes | $60,000 | Mitigate: check data during collection and set cleaning rules early |
| Older bank systems need extra integration work | $36,000 | Mitigate: test in a safe environment first, with vendor support ready |
| Model catches fewer than 85% of high-risk accounts | $25,000 | Mitigate: build a simple model early and leave time for tuning |

| Risk register | PI matrix and contingency reserve |
|---|---|
| ![Risk register](images/09-risk-register.png) | ![PI matrix](images/10-pi-matrix-contingency.png) |

---

## Recommendations

1. Approve the project at CAD $2M and 52 weeks, with both reserves held as planned.
2. Fix data quality first, because it is the highest-EMV risk.
3. Bring Compliance, Privacy and Model Risk Management in from planning (OSFI Guideline E-23 takes effect May 1, 2027).
4. Make analysts partners: give them a pilot role and train 100% of them by week 40.
5. Use slack in non-critical work (reports, training materials) to smooth the month-6 workload peak.

## What I learned

- **Tie every KPI to a strategic objective.** Building the Balanced Scorecard first made it easier to define quality metrics and success criteria later.
- **Reserves should come from the risk analysis, not a guess.** Calculating the contingency reserve from EMVs made the $2M budget easy to defend.
- **Earned value shows problems early.** A one-week slip at week 13 appears clearly in SPI before it becomes a missed deadline.
- **People decide whether a system succeeds.** The stakeholder analysis showed the analysts' buy-in mattered as much as the model's accuracy.

*Our team used Claude (Anthropic) to help lay out slides from our own project data, as disclosed in the appendix of the presentation. Week-13 performance figures are hypothetical.*
