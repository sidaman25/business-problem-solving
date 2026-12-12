# Business Problem Solving — Structured Thinking & Hypothesis Design

Two structured problem-solving exercises from my data analytics training (Super 30 cohort, Analytics Shiksha), focused on the **Business Problem Solving** module: MECE decomposition, level-by-level structured thinking, and hypothesis-question design.

Both diagrams frame a business problem *before* touching data — breaking it into mutually exclusive, collectively exhaustive branches down to testable hypothesis questions. They are problem-framing and hypothesis-design exercises, not data findings: the next step in a real engagement would be sizing each branch with data and prioritising by impact.

## 1. Improving Fraud Detection Accuracy — Structured Thinking (Level 1–4)

**Problem:** The National Investigation Unit of ABC Insurance Group handles health insurance claims and is seeing a high fraud rate — up 4% compared to last year. Their current fraud detection model, provided by an external vendor, fails to detect many fraudulent claims. The ask: understand how to improve the detection solution so fraudulent claims are identified with high accuracy.

**Approach:** The problem is split into **Internal** factors (what the insurer controls) and **External** factors (what is happening to the insurer), then drilled down four levels — core category → sub-category → hypothesis → end questions — ending in **66 hypothesis questions**, mostly framed as Q1 last year vs this year comparisons.

- **Internal:** Model Performance & Design (false positives/negatives, feature set, outdated model, threshold design) · Data Quality & Coverage · Investigation & Feedback Process · Rules & Alerts Configuration
- **External:** Fraud Pattern Evolution · Provider & Network Behavior · Claimant Demographics & Behavior Patterns

![Improving Fraud Detection Accuracy — Structured Thinking (Level 1–4)](fraud-detection-structured-thinking.png)

## 2. Claim Denial Rate 8% → 15% — Hypothesis Tree

**Problem:** A claim denial rate that rose from 8% to 15% over the latest three months. Is the insurer causing it, or is the outside world? *(Self-chosen problem, built independently of the assignment above.)*

**Approach:** The same internal/external MECE split, with every candidate cause carrying exactly two hypothesis questions: *did its incidence increase between the two periods?* and *was the denial rate higher for affected claims than for comparable unaffected claims?* — separating causes that merely grew from causes that actually drove the rise. **38 hypothesis questions** in total.

- **Internal (insurer-controlled):** Claims Processing · Data and Technology · Workforce and Operations · Coverage and Clinical Policy · Payment Integrity
- **External (provider / member / environment):** Claim Mix and Utilization · Provider Submission Quality · Authorization and Eligibility · Regulatory and Contractual Environment

![Claim Denial Rate 8% → 15% — Hypothesis Tree](claim-denial-rate-hypothesis-tree.png)

## Method

- **MECE decomposition** — internal vs external first, so ownership (fix it ourselves vs adapt to it) is clear from the top level.
- **Structured thinking to level 4** — no branch stops at a vague cause; each one ends in questions data can answer.
- **Hypothesis questions, not conclusions** — every leaf is phrased so it can be proven or disproven with a defined comparison (period vs period, affected vs unaffected).

## About

**Aman Siddiqui** — physiotherapist (MPT, Sports Medicine) transitioning into data analytics. Training in Excel, SQL, Python and Power BI, with a focus on business problem solving and verification-led analysis.

- GitHub: [github.com/sidaman25](https://github.com/sidaman25)
- LinkedIn: [linkedin.com/in/aman-siddiqui-pt](https://www.linkedin.com/in/aman-siddiqui-pt)
